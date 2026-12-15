---
title: "TryHackMe: Fixit"
date: "2026-12-15"
author: frosty
categories:
  - "writeups"
tags:
  - "tryhackme"
  - "splunk"
  - "siem"
---

![Image](assets/img/writeups/tryhackme/fixit/fixit-0.png)

## Fixit - Splunk Challenge

Welcome to this hands-on Splunk challenge room. In this scenario, you've just completed your third screening interview for a SOC Level 2 role at MSSP Cybertees Ltd, and you're now faced with the final assessment to test your knowledge. You'll be given access to a Splunk instance receiving network logs from an unknown source. The data isn't arriving in a usable state, so before you can analyze what's happening on the network, you must Fixit!

Sample logs:
```
[Network-log]: User named Emily Clark from Finance department accessed the resource Cybertees.THM/contact.html from the source IP 192.168.1.4 and country
Japan at: Mon Dec  1 10:13:38 2025
[Network-log]: User named Robert Wilson from HR department accessed the resource Cybertees.THM/signup.html from the source IP 10.0.0.2 and country
Germany at: Mon Dec  1 10:13:42 2025
[Network-log]: User named Patricia Allen from Finance department accessed the resource Cybertees.THM/checkout.html from the source IP 172.16.0.1 and country
Mexico at: Mon Dec  1 10:13:48 2025
```

## Our Objectives

This challenge is divided into three phases

1. **Fix event boundaries** for the incoming logs
2. **Extract custom fields** from the available events
3. **Analyze event data** to uncover network activity

Splunk is located in `/opt/splunk/bin/splunk`

## Phase 1 - Fixing Event Boundaries
Because the events from the application go over multiple lines, splunk currently interprets these as different logs. We do not want this because this makes searching difficult, and inconsistent. If we open the FIXIT app in Splunk, we can see the issue.

![Image](assets/img/writeups/tryhackme/fixit/fixit-2-badLogs.png)

The primary directory of the splunk application FIXIT is located at `/opt/splunk/etc/apps/fixit`.

![Image](assets/img/writeups/tryhackme/fixit/fixit-1-inputs.png)

we can fix this issue, by using splunk's `BREAK_ONLY_BEFORE`. The multiline log entries are being split into separate events because Splunk breaks events on every new line by default. To fix this, configure the sourcetype in `props.conf` on the indexer or heavy forwarder so Splunk merges lines into one event and only starts a new event when a line begins with the `[Network-log]` tag. The regex that we need is `^\[Network-log\]:`

So `props.conf` should look something like this

```
[network_logs]
SHOULD_LINEMERGE = true
BREAK_ONLY_BEFORE = \[Network-log\]
```

## Phase 2 - Extracting Custom Fields
To add the custom fields, we'll need to modify some more files, like `transforms.conf` and `fields.conf` while making one small addition to `props.conf` .

```props.conf
TRANSFORMS-network = network_custom_fields
```

```transforms.conf
[network_custom_fields]
REGEX = User named (.+?) from (.+?) department accessed the resource ([^/\s]+)(/\S*) from the source IP (\d{1,3}(?:\.\d{1,3}){3}) and country\s+(.+?)\s+at:
FORMAT = Username::$1 Department::$2 Domain::$3 URI::$4 SourceIP::$5 Country::$6
WRITE_META = true
```

```fields.conf
[Username]
INDEXED = true

[Department]
INDEXED = true

[Domain]
INDEXED = true

[URI]
INDEXED = true

[SourceIP]
INDEXED = true

[Country]
INDEXED = true
```

![Image](assets/img/writeups/tryhackme/fixit/fixit-3-props.png)

![Image](assets/img/writeups/tryhackme/fixit/fixit-4-transforms.png

![Image](assets/img/writeups/tryhackme/fixit/fixit-5-fields.png)

Restart splunk and let's see if it worked, for example by clicking "All Fields" to select more fields. If it worked, you should see the fields from `fields.conf`. To restart Splunk you need to do (in root context) `/opt/splunk/bin/splunk restart`

![Image](assets/img/writeups/tryhackme/fixit/fixit-6-select-fields.png)

## Phase 3 - Analyzing Event Data

From here, it should be basic splunk searches to find the relevant answers.

Q: After you’ve extracted the relevant fields, what `Domain` appears in the log data?

A: search with this:

```spl
Domain=*
| top Domain
```

Q: How many `Username` field values exist within the events generated?

A: search with this:

```spl
Username=*
| stats dc(Username) AS unique_users
```

Q: How many `URI` field values were you able to extract from the available logs?

A: search with this:

```spl
URI=*
| stats dc(URI) as Unique_URI
```

Q: As you begin analyzing the network traffic, how many individual `/products` pages appear in the data?

A: search with this:

```spl
URI="/products*"
| stats dc(URI) as Product_Pages
```

Q: What is the only `URI` field value found in the event data without a file extension?

A: search with this:

```spl
URI="/*/"
| top URI
```

Q: Who is the most active User on the network?

A: search with this:

```spl
Username=*
| top Username
| head 5
```

Q: How many unique IP ranges are represented in the observed network traffic?

A: search with this:

```spl
Username=*
| eval ip_range=case(
    cidrmatch("10.0.0.0/8", SourceIP), "10.0.0.0/8",
    cidrmatch("172.16.0.0/12", SourceIP), "172.16.0.0/12",
    cidrmatch("192.168.0.0/16", SourceIP), "192.168.0.0/16",
    true(), "other/public")
| stats dc(ip_range) AS unique_ranges values(ip_range) AS ranges
```

Q: Which user accessed the `secret-document.pdf` on your client's server?

A: search with this:

```spl
URI=*Secret-Document.pdf
| top Username
```
