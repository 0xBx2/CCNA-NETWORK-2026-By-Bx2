<img src="../Assets/Lab29-Extended-ACLs-By-Bx2.png">

# Lab 29 — Extended ACLs: Destination and Port-Based Filtering

## لاب 29 — الـ Extended ACL: فلترة بالوجهة والبورت

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 55 – 65 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

الـ Standard ACL بتعرف المصدر بس. لو عايز تمنع جهاز من **خدمة معينة** على سيرفر معين وتسيب باقي الخدمات شغالة، محتاج **Extended ACL**.

الـ Extended بتقدر تحدد: البروتوكول (IP / TCP / UDP / ICMP)، المصدر، الوجهة، والبورت. ده بيخليها أداة دقيقة، ومكان وضعها بيبقى قريب من المصدر.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
   PC1 PC2 ── G0/0 ── R1 ── S0/0/0 ── R2 ── G0/0 ── SRV1 (DNS)
   PC3 PC4 ── G0/1 ──        203.0.113.0/30      └─ G0/1 ── SRV2 (web)
```

| Device | Interface | IP |
|---|---|---|
| R1 | G0/0 / G0/1 / S0/0/0 | 172.16.1.254 / 172.16.2.254 / 203.0.113.1 |
| R2 | S0/0/0 / G0/0 / G0/1 | 203.0.113.2 / 192.168.1.254 / 192.168.2.254 |
| PC1 / PC2 | Fa0 | 172.16.1.1 / 172.16.1.2 |
| PC3 / PC4 | Fa0 | 172.16.2.1 / 172.16.2.2 |
| SRV1 | Fa0 | 192.168.1.100 (DNS) |
| SRV2 | Fa0 | 192.168.2.100 (web) |

___
<br>

# Step By Step

## خطوات التنفيذ

**Policy A — منع شبكة 172.16.2.0/24 من الوصول لـ PC1 بس**

```cisco
R1(config)#ip access-list extended block_pc1
R1(config-ext-nacl)# deny ip 172.16.2.0 0.0.0.255 host 172.16.1.1
R1(config-ext-nacl)# permit ip any any
```

```cisco
R1(config)#interface g0/0
R1(config-if)#ip access-group block_pc1 in
```

```cisco
R1#show ip access-lists block_pc1
```

```text
Extended IP access list block_pc1
    10 deny ip 172.16.2.0 0.0.0.255 host 172.16.1.1
    20 permit ip any any
```

**Policy B — منع شبكة 172.16.1.0/24 من خدمة DNS على SRV1**

```cisco
R1(config)#ip access-list extended block_DNS_SRV1
R1(config-ext-nacl)# deny udp 172.16.1.0 0.0.0.255 host 192.168.1.100 eq domain
R1(config-ext-nacl)# permit ip any any
```

```cisco
R1(config)#interface g0/0
R1(config-if)#ip access-group block_DNS_SRV1 in
```

<div dir="rtl">

كلمة `domain` اختصار للبورت **53**. وتقدر تكتب `eq 53` برضه. البورت اللي بيتحدد هنا هو بورت **الوجهة**، وده اللي بيخلي الفلتر دقيق.

</div>

**Policy C — منع الوصول لموقع الويب بس**

```cisco
ip access-list extended block_web
 deny tcp 172.16.2.0 0.0.0.255 host 192.168.2.100 eq 80
 deny tcp 172.16.2.0 0.0.0.255 host 192.168.2.100 eq 443
 permit ip any any
```

**Step 4 — Verify**

```cisco
R1#show ip access-lists
show ip interface g0/0
```

```text
PC1>ping 192.168.1.100
Packets: Sent = 4, Received = 4, Lost = 0
```

<div dir="rtl">

الـ ping بيفضل شغال لأننا منعنا UDP/53 بس. لو جربت تفتح DNS من PC1 هيفشل، لكن باقي الاتصال شغال. ده الفرق بين extended و standard.

</div>

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| Extended ACL | فلتر بالمصدر والوجهة والبورت |
| eq | يساوي بورت معين |
| host | عنوان واحد محدد |
| domain | اختصار بورت 53 (DNS) |
| any | أي مصدر أو وجهة |

___
<br>

# Quick Review

## مراجعة سريعة

**What can an extended ACL match that a standard one can't?**
الوجهة، البروتوكول، والبورت.

**Where should an extended ACL be placed?**
قريب من المصدر.

**Which port does "domain" mean?**
53.

**Why does ping still work after blocking DNS?**
لأننا منعنا UDP/53 بس، مش ICMP.

**What is the keyword for a single specific IP?**
`host`.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تحط extended ACL قريب من الوجهة.** بتقلل الكفاءة، والباقة بتتحرك في الشبكة قبل ما تتمنع.

**2. تنسى `permit ip any any`.** كل حاجة هتتقفل.

**3. تحدد البورت الغلط.** DNS = 53، HTTP = 80، HTTPS = 443.

**4. تمنع TCP وتفتكر إنك منعت كل حاجة.** ICMP و UDP لسه شغالين.

**5. تحط `host` قبل العنوان.** الترتيب: `deny <protocol> <source> <destination> eq <port>`.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **Extended ACL: source, destination, protocol, port, near the source.**
>
> **الـ extended: مصدر ووجهة وبروتوكول وبورت، وقريبة من المصدر.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

الـ standard ACL زي ما تكون بتقول للبواب "ممنوع فلان يدخل العمارة". مفيش تفاصيل. أما الـ extended فزي ما تقوله "فلان ممنوع يدخل الشقة رقم 3 بس، ويقدر يدخل أي شقة تانية".

الفرق ده هو اللي بيخليك تقدر تمنع خدمة واحدة وتسيب الباقي شغال. زي ما عملنا مع DNS: منعنا UDP/53 على السيرفر، لكن الـ ping لسه شغال، والويب لسه شغال.

حاجة مهمة: البورت اللي بتحدده هو بورت الوجهة. يعني "الجهاز ده مش هيقدر يوصل للسيرفر ده على البورت ده".

والـ extended بتتحط قريب من المصدر، عشان الباقة تتمنع بدري وما تاخدش طريق في الشبكة على الفاضي.

ولو نسيت `permit ip any any`، كل حاجة هتتقفل، وهتقعد ساعة تدور ليه الشبكة وقفت.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
