# Oracle Central Discovery Diagnostics for Zabbix 7.4

A centralized, API-based collector for Oracle low-level discovery (LLD) errors in multi-proxy Zabbix environments. It identifies the affected source host and its configured IP, classifies errors, provides operator routing instructions, and reduces repeated text history. It supplements existing Oracle monitoring; it is not a database connectivity check.

## Repository contents

| File | Purpose |
|---|---|
| `oracle_central_collector.yaml` | Zabbix 7.4 host export: master item, dependent LLD, diagnostic item and trigger prototypes, collector health item and trigger, and configurable macros. |
| `oracle_central_collector_preprocessing.txt` | Editable JavaScript source; identical to the script embedded in the YAML. |
| `README.md` | Installation, configuration, customization and validation guide. |

## Architecture

```mermaid
flowchart TD
    A[Existing Oracle hosts and proxies] --> B[Zabbix server and API]
    B -->|host.get| C[Server-monitored central collector]
    C --> D[JavaScript: source host, IP, error classification]
    D --> E[Dependent LLD]
    E --> F[Per-host diagnostic item and trigger]
    D --> F
    D --> G[Collector health item and availability trigger]
```

The collector runs on the Zabbix server. Source hosts remain assigned to their existing proxies. The proxies do not need to reach the frontend API for this collector. Multiple collectors may be deployed for separate host groups; all can share the same API endpoint, so an API outage remains a common dependency.

## Requirements

- Zabbix 7.4.x server and frontend; permission to import and configure hosts.
- Existing Oracle discovery keys beginning with `oracle.`; customize the JavaScript rule filter if your keys differ.
- HTTPS access from the Zabbix server to the frontend API and a trusted certificate.
- A dedicated, preferably read-only API user/token with access to `host.get` and all target groups. Do not publish real tokens or production addresses.

## Quick start

> Import the YAML once, configure the three required macros, test the master item, and enable the collector. No agent, additional software, or access to the source operating system is needed.

## Installation

1. Open **Data collection > Hosts > Import** and select `oracle_central_collector.yaml`. Enable creation of missing hosts, groups and objects; do not select Delete missing for an existing deployment. Back up existing settings before an update.
2. Open **Oracle Central Collector**. The imported host starts disabled to prevent polling placeholder configuration. Keep **Monitored by: Server**. No agent interface is required on the collector itself.
3. Under **Macros**, set the real URL, secret token, and target group IDs. Find the IDs by opening each target group under **Data collection > Host groups** and inspecting its `groupid` URL parameter, or use the `hostgroup.get` API with an authorized account. Review all timing values below. The group IDs are from your Zabbix instance, not the collector's own group.
4. Test the master item before enabling the host. For a secret macro, enter the token in the test dialog only if required. Verify the JSON response contains the expected hosts, `interfaces` and `discoveryRules`, and the processed result contains `hosts`, `reports`, and `health: 1`.
5. Enable the collector. Run **Execute now** on the master item; after LLD has created resources and configuration cache has refreshed, run it again. Check Latest data and Problems on the collector.
6. Validate all groups and alarm routing before disabling any old diagnostic checks. Do not intentionally disrupt a production database to test recovery.

## Configuration reference

Change these values under **Data collection > Hosts > Oracle Central Collector > Macros**. No JavaScript editing is required for these settings.

| Macro | Default / placeholder | Purpose |
|---|---|---|
| `{$ORACLE.LLD.API.URL}` | `https://zabbix.example.org/api_jsonrpc.php` | Full API endpoint; include the frontend path where applicable. |
| `{$ORACLE.LLD.API.TOKEN}` | Empty secret | Enter your own API token. |
| `{$ORACLE.GROUP.IDS}` | `["0"]` | Replace with a nonempty JSON array of real host group ID strings, e.g. `["101","102"]`. |
| `{$ORACLE.POLL.INTERVAL}` | `10m` | Master HTTP polling interval. |
| `{$ORACLE.API.TIMEOUT}` | `30s` | HTTP request timeout. |
| `{$ORACLE.HISTORY}` | `3d` | Text and health history retention. |
| `{$ORACLE.REPORT.HEARTBEAT}` | `2d` | Re-store unchanged diagnostic values before history expires. |
| `{$ORACLE.LLD.HEARTBEAT}` | `1h` | Reprocess unchanged host discovery arrays. |
| `{$ORACLE.HEALTH.NODATA}` | `35m` | Collector availability threshold; keep it longer than several polling cycles. |
| `{$ORACLE.LOST.DISABLE}` | `1d` | Disable resources no longer discovered. |
| `{$ORACLE.LOST.DELETE}` | `30d` | Delete lost resources after the specified period. |

**Required macros:** URL, token and group IDs. The other macros are optional tuning parameters.

The HTTP item uses **Raw data** because group IDs are injected as a JSON array (without surrounding quotes). Keep TLS peer/host verification enabled and avoid redirects; correct the URL or trust chain rather than disabling verification. If a response fails with `-32700`, check the expanded JSON and array macro. As a fallback, replace `{$ORACLE.GROUP.IDS}` in the body with a literal JSON array (for example `["101","102"]`) and select **JSON data**. When using the literal array, changing the group-ID macro will no longer affect the request. If `Not authorized`, check token, role and Authorization header forwarding.

### Multiple collectors / group-based partitioning

Use the host's **Full clone / Clone** feature as available; verify all items, prototypes and triggers were copied and master-item links and trigger expressions reference the cloned collector. Rename each collector and change only `{$ORACLE.GROUP.IDS}` (and token/URL if required). Example: one collector with `["101"]`, another with `["102","103"]`, and another with `["104"]`. These IDs are illustrative. No name-prefix filter is used. Use disjoint host membership to prevent duplicate diagnostics; multiple groups in one request are treated as a union. Keep the collector group separate from the source groups.

### Master request

POST with `Content-Type: application/json-rpc` and `Authorization: Bearer {$ORACLE.LLD.API.TOKEN}`. Request body (macro substitution occurs before transmission):

```json
{
  "jsonrpc": "2.0",
  "method": "host.get",
  "params": {
    "output": ["hostid", "host", "name"],
    "monitored_hosts": true,
    "groupids": {$ORACLE.GROUP.IDS},
    "selectInterfaces": ["interfaceid", "type", "main", "useip", "ip", "dns"],
    "selectDiscoveryRules": ["name", "key_", "status", "state", "error"]
  },
  "id": 1
}
```

### Where to make changes

| Desired change | Location in Zabbix / repository |
|---|---|
| API address, token, target groups | Collector host > Macros (required after import). |
| Polling, timeout, retention, heartbeat, no-data threshold | Collector host > Macros; keep timing settings consistent. |
| Split collection by business unit or zone | Full clone the collector; use a unique technical host name and group array for each clone. |
| Modify request fields or hard-code group IDs | Items > `oracle.central.get` > Request body; retain `selectInterfaces` and `selectDiscoveryRules`. |
| Error interpretation or team routing | Items > `oracle.central.get` > Preprocessing > JavaScript; see the functions below. |
| Source host/IP format, item tags | Discovery > Item prototypes; update Name and Tags. Keep the host-ID key stable. |
| Problem name, severity, tags, recovery | Discovery > Trigger prototypes. |
| Collector availability severity or routing | Host > Triggers > collector availability trigger. |
| Actual delivery to chat, email or on-call team | Alerts > Actions; configure your local media and routing separately. |
| Reuse the repository with modified JS | Update the TXT file and the embedded JavaScript in the YAML together. |

### Customize the JavaScript

Open **Items > Oracle: Central Discovery Collector > Preprocessing > JavaScript**. The standalone TXT is the same code as the YAML; if editing the repository, update both copies. The following code locations are site-specific:

| Code location | What to change |
|---|---|
| `ROOT_DELIVERY_CHECK` | Set `false` if your OS routing does not require the manual delivery check. |
| `ROOT_DELIVERY_SYSTEM` | Replace `Collab` with your local system name. |
| `sourceIP(h)` | Adjust the interface selection policy if your Oracle address is associated with another interface. |
| `report(h, ip)` | Change discovery key matching (`/^oracle\./i`), team assignments and escalation instructions. |
| `meaning(c)` | Add or modify error-code explanations. |
| `clean(raw)` and `extractPairs(raw)` | Change normalization, credential masking and recognized code patterns. Review redaction before use. |

The default policy selects the primary IP-based Zabbix agent interface, then a secondary IP-based agent interface, then other IP-based interfaces (primary before secondary). Ties are resolved deterministically by interface ID. Hosts without a configured IP-based interface, or with missing or non-array `interfaces` metadata, show `N/A`; DNS-only interfaces are not resolved. Missing interface metadata does not stop collection for other hosts. Verify `selectInterfaces` in the master request if IPs are unexpectedly unavailable. Collector health indicates successful diagnostics processing, not completeness of interface metadata. This is the configured Zabbix interface IP, not a verified database listener address or all server IPs. Change `sourceIP()` for alternative inventory or interface policies. Do not substitute `{HOST.IP}` for source IP: the actual Zabbix host of these items is the collector.

## Objects and data flow

| Object | Key / expression | Configuration |
|---|---|---|
| HTTP master | `oracle.central.get` | Text; no history; JavaScript; no throttling. |
| Dependent discovery | `oracle.central.discovery` | `$.hosts`; LLD heartbeat. |
| Diagnostic item prototype | `oracle.central.diagnostics[{#ORACLE.HOSTID}]` | Text; `$.reports['{#ORACLE.HOSTID}']`; heartbeat and history macros. |
| Diagnostic trigger prototype | `find(/Oracle Central Collector/oracle.central.diagnostics[{#ORACLE.HOSTID}],,"regexp","^ERROR")=1` | Average; single event; recovery on `OK`. |
| Health item | `oracle.central.health` | Numeric unsigned; `$.health`; no throttling; no trends. |
| Health trigger | `nodata(/Oracle Central Collector/oracle.central.health,{$ORACLE.HEALTH.NODATA})=1` | High; no valid collector data. |

LLD macros are embedded in the output and need no manual mapping:

| Macro | Value |
|---|---|
| `{#ORACLE.HOSTID}` | Stable source host ID (item key identity). |
| `{#ORACLE.HOST}` | Technical source host name. |
| `{#ORACLE.NAME}` | Visible source host name. |
| `{#ORACLE.IP}` | Selected source interface IP or `N/A`. |

Item name: `Oracle: Discovery diagnostics [{#ORACLE.HOST} | {#ORACLE.IP}]`.

Trigger name: `Oracle: Discovery failure on {#ORACLE.HOST} [{#ORACLE.IP}]`.

Both include tags `Oracle Host`, `Oracle Host ID`, `Oracle IP` and `Component`. Trigger tags additionally include `Source`. Event tags describe the event when created; existing open events may retain earlier tags/name if an IP changes. LLD updates the item and trigger definitions after a successful discovery cycle. The source host is not the Zabbix owner of the generated objects; use the source tags to filter Problems and route notifications.

## Example report

```text
ERROR | CHECK COLLAB FIRST | NOTIFY: Zabbix Admin + OS Team (only if Root Delivered) | CODE: DPI-1047

Host: oracle-db-01
IP: 192.0.2.25

Discovery errors may not be the current connection cause.

ERROR: DPI-1047
Meaning: Oracle Client library cannot be loaded.
Error details: DPI-1047: libclntsh.so: No such file or directory.

MANDATORY ROOT DELIVERY CHECK
Check the server Root Deliver status in Collab before notifying the OS Team.
NOT Root Delivered: Notify the Zabbix Admin only for the OS-related error.
Root Delivered: Notify the OS Team and Zabbix Admin for the OS-related error.
If the status cannot be confirmed, contact the Zabbix Admin before notifying the OS Team.

REQUIRED ACTIONS
1. Review the complete original error text for all affected discoveries.
2. Send the full error to the monitoring group after removing secrets.
3. Call Zabbix Admin by phone. Call the OS Team only if Root Delivered is confirmed in Collab.
4. Confirm receipt and follow up.
```

Healthy supported discoveries return exactly `OK`. Host name and IP remain available in the item name and tags. A healthy discovery state is not proof of overall database health. `NO_ORACLE_RULES` is reported for target hosts lacking an enabled Oracle rule; select Oracle-only groups or explicitly customize this behavior for mixed database groups.

| Code family | Default routing policy |
|---|---|
| DPI | Zabbix Admin; OS Team only after confirmed Root Delivery if enabled. |
| ORA / TNS | Database Team (DBA). |
| DPY / UNKNOWN | Monitoring Team and Zabbix Admin. |
| NO_ORACLE_RULES | Zabbix Admin. |

`ORA-00000` is ignored as a standalone error code; a failed discovery with no recognized real code is still UNKNOWN. Routing is an operational policy, not proof of root cause. Multiple distinct errors retain their relevant teams. Root Delivery is a manual check, not a Collab API integration. Configure Zabbix trigger actions separately; this export does not send messages or make calls.

## Deduplication and storage

The JavaScript groups unique normalized code/message pairs, sorts them and removes documentation-help text and selected credential patterns. Discovery name, count and ordering do not enter the report. The item heartbeat compares the complete resulting string, so an error report is written if its code/details, source host/IP or static reporting policy changes. A host/IP change is intentionally treated as a meaningful metadata update. For unchanged reports, Zabbix re-stores a value every two days by default; recovery to `OK` is stored immediately on the next successful collection. Healthy values are deduplicated as well. Restarting preprocessing or changing configuration can cause an extra write.

With a 10-minute interval and 300 source hosts, a single collector makes 144 API requests/day (versus 43,200 for one request per source host). Three collectors make 432/day. In a rolling 3-day window with stable data, expect roughly 300–600 diagnostic rows total, plus health rows (432 per collector). Actual data size depends on error length, database engine, indexes and changes. Master history is disabled. Keep report heartbeat shorter than history. In **Administration > Housekeeping**, verify that the history override does not replace the 3-day item retention. Deletion is performed by housekeeping and need not occur at the exact expiry time; physical disk files may not shrink immediately. In **Administration > General > GUI**, set **Max history display period** to at least `3d` if permitted; otherwise use a report heartbeat of `12h` to keep stable reports within a 24-hour display window. The GUI setting is global and does not control retention.

### Heartbeat placement (important)

| Object | Throttling | History |
|---|---|---|
| HTTP master | None | Do not store |
| Dependent discovery | Discard unchanged with heartbeat `1h` | Not applicable |
| Diagnostic item prototype | Discard unchanged with heartbeat `2d` | `3d` |
| Collector health | None | `3d` (trends disabled) |

The master and health item must not be throttled. With the default 10-minute polling interval the health item receives `1` for each valid processed master response, and `nodata()` raises a High-severity event after 35 minutes without data. The health event is not timeout-specific. Do not use `nodata()` on the unpersisted master or on the throttled diagnostic items. For immediate unsupported-item notifications, configure an Internal action separately. Do not use a normal `Discard unchanged` without heartbeat for diagnostic values with finite retention: a long-lived report could expire without being refreshed.

## Troubleshooting and validation

| Symptom | Check |
|---|---|
| Timeout / bad hostname | Collector server connectivity, URL macro, DNS, TLS and API load. |
| API parse/authentication errors | Raw body macro expansion, Authorization header, token and API role. |
| No monitored hosts returned | Group IDs, API permissions, enabled hosts; empty result deliberately fails rather than silently removing resources. |
| No items discovered | Test `$.hosts`, verify prototypes, run master again after configuration refresh. |
| IP = N/A | Verify `selectInterfaces` in the request and `interfaces` in the raw API result; check source host interface type, use-IP flag and configured address. |
| Incorrect IP | Customize `sourceIP()`; compare with original host interface. |
| Health trigger fires | No valid master result reached the health item for the configured period. Investigate the master item's Info error; this is not a timeout-only trigger. |
| Old report | Compare current source discovery Info and collector health; inspect History/GUI period and housekeeping. |

Validate with two hosts in different zones, one healthy and one with an existing Oracle error. Compare host IDs and IPs with the source host interface. Confirm item names, trigger names, tags, `OK`, error updates and recovery; validate a DNS-only host if applicable. Confirm duplicated code/message pairs do not alter reports. Do not submit real production error text to public issues.

## Limitations

- API results reflect the most recently recorded discovery state, which may be stale. A successful collector poll does not force source Oracle discovery to execute.
- An API permission change can hide some source hosts without failing the entire request. Review discovered host counts and lost resources. An unavailable collector cannot refresh existing reports; no-data monitoring is separate.
- One trigger per source host uses single-event mode: a changed error while the trigger is already in PROBLEM does not necessarily create a new event. Operational data shows the latest stored first line; existing event names/tags may reflect event creation time.
- Error reports are normalized, not verbatim original discovery logs; review the full source error before sharing. Credential masking is best effort. Zabbix/database text and preprocessing limits apply; very large reports or API responses may need smaller group batches.
- The included YAML follows the Zabbix 7.4 export structure; JavaScript and YAML are tested locally with fixtures, not imported into a live Zabbix instance. Validate on a test instance before production deployment.

## Validation status

The repository package has been checked locally for YAML parsing, matching embedded and standalone JavaScript, and representative JavaScript fixtures. It has not undergone a live Zabbix import in this environment. Test it on your own Zabbix 7.4 instance before production rollout. No API credentials, real group IDs, or production IPs are included.

## References

- [Zabbix 7.4 host export/import](https://www.zabbix.com/documentation/7.4/en/manual/xml_export_import/hosts)
- [host.get API](https://www.zabbix.com/documentation/7.4/en/manual/api/reference/host/get)
- [Host interface object](https://www.zabbix.com/documentation/7.4/en/manual/api/reference/hostinterface/object)
- [HTTP agent](https://www.zabbix.com/documentation/7.4/en/manual/config/items/itemtypes/http)
- [Low-level discovery](https://www.zabbix.com/documentation/7.4/en/manual/discovery/low_level_discovery)
- [Dependent items](https://www.zabbix.com/documentation/7.4/en/manual/config/items/itemtypes/dependent_items)
- [Item preprocessing](https://www.zabbix.com/documentation/7.4/en/manual/config/items/preprocessing)
- [Housekeeping](https://www.zabbix.com/documentation/7.4/en/manual/web_interface/frontend_sections/administration/housekeeping)
- [Tagging](https://www.zabbix.com/documentation/7.4/en/manual/config/tagging)

Created by Sina Radka
