<img src="../Assets/Lab32-DNS-By-Bx2.png">

# Lab 32 — DNS Configuration and Name Resolution

## لاب 32 — إعداد الـ DNS وتحويل الأسماء

> **Level:** Beginner · **Tool:** Cisco Packet Tracer · **Time:** 45 – 55 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

محدش بيحفظ عناوين IP. الناس بتكتب أسماء. واللي بيحول الاسم لعنوان هو **DNS**.

في اللاب ده هتظبط الـ DNS على الأجهزة، وهتشوف الفرق بين **DNS server** و **host entries** المحفوظة على الراوتر نفسه.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
   PC1 PC2 PC3 ── SW1 ── R1 ── 203.0.113.0/30 ── Internet Router ── DNS / Web Server
                          192.168.0.254/24
```

| Device | Interface | IPv4 | Gateway | DNS |
|---|---|---|---|---|
| R1 | G0/0 | 203.0.113.1/30 | - | 1.1.1.1 |
| R1 | G0/1 | 192.168.0.254/24 | - | 1.1.1.1 |
| Internet Router | - | 203.0.113.2/30 | - | - |
| PC1 | Fa0 | 192.168.0.1/24 | 192.168.0.254 | 1.1.1.1 |
| PC2 | Fa0 | 192.168.0.2/24 | 192.168.0.254 | 1.1.1.1 |
| PC3 | Fa0 | 192.168.0.3/24 | 192.168.0.254 | 1.1.1.1 |
| DNS Server | - | 1.1.1.1 | - | - |

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Default route first**

```cisco
R1(config)#ip route 0.0.0.0 0.0.0.0 203.0.113.2
```

```cisco
R1#show ip route
S*    0.0.0.0/0 [1/0] via 203.0.113.2
```

<div dir="rtl">

من غير مسار افتراضي، الراوتر مش هيوصل للـ DNS server اللي برّه. الـ DNS محتاج شبكة شغالة الأول.

</div>

**Step 2 — Set DNS on the PCs**

```text
PC1> IPv4 Address:     192.168.0.1
      Subnet Mask:      255.255.255.0
      Default Gateway:  192.168.0.254
      DNS Server:       1.1.1.1
```

<div dir="rtl">

كرر نفس الشيء على PC2 و PC3. لو نسيت الـ DNS server، الجهاز مش هيعرف يحول أي اسم.

</div>

**Step 3 — Test name resolution**

```text
PC1>ping www.bx2lab.com
Pinging www.bx2lab.com [203.0.113.10] with 32 bytes of data:
Reply from 203.0.113.10: bytes=32 time=1ms TTL=126
```

<div dir="rtl">

لو الاسم اتحول لعنوان، يبقى الـ DNS شغال. لو ظهر "Ping request could not find host"، المشكلة في إعدادات الـ DNS على الجهاز أو في الوصول للسيرفر.

</div>

**Step 4 — Name resolution on the router itself**

```cisco
R1(config)#ip domain-lookup
R1(config)#ip name-server 1.1.1.1
```

**Step 5 — Static host entries on the router**

```cisco
R1(config)#ip host server1 203.0.113.10
R1(config)#ip host server2 203.0.113.11
```

```cisco
R1#show hosts
R1#ping server1
```

<div dir="rtl">

`ip host` بيعمل لستة أسماء محلية على الراوتر، ومش محتاج DNS server خالص. مفيدة للأجهزة اللي بتتعامل معاها كتير.

</div>

**Step 6 — Verify the whole chain**

```text
PC1>nslookup www.bx2lab.com
Server:  1.1.1.1
Address: 1.1.1.1
Name:    www.bx2lab.com
Address: 203.0.113.10
```

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| DNS | نظام تحويل الأسماء لعناوين |
| Name Server | السيرفر اللي بيرد على الاستعلامات |
| A Record | سجل يربط اسم بعنوان IPv4 |
| ip host | اسم محفوظ على الراوتر نفسه |
| domain-lookup | تفعيل البحث بالاسم على الراوتر |

___
<br>

# Quick Review

## مراجعة سريعة

**What does DNS do?**
بيحول الأسماء لعناوين IP.

**Where do the PCs get the DNS server address?**
من إعداداتهم اليدوية أو من DHCP.

**What does `ip host` do?**
بيعمل اسم محلي على الراوتر بدون DNS server.

**Which command enables name lookup on a router?**
`ip domain-lookup`.

**Why does DNS need a working route?**
عشان الاستعلام لازم يوصل للسيرفر.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تنسى تحط DNS server على الأجهزة.** الأسماء مش هتتحول.

**2. تحط DNS server مش متوصل من الشبكة.** الاستعلام بيضيع.

**3. تنسى المسار الافتراضي على الراوتر.**

**4. تخلط بين `ip host` و DNS.** الأول محلي على الجهاز، والتاني سيرفر.

**5. تفتكر إن DNS بيشتغل من غير IP.** لازم يكون فيه اتصال شبكي شغال.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **Names are for people, addresses are for routers. DNS is the bridge.**
>
> **الأسماء للناس والعناوين للراوترات، والـ DNS هو الكوبري.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

محدش بيفضل يكتب 203.0.113.10 كل شوية. الناس بتحفظ اسم زي `www.bx2lab.com` وخلاص. اللي بيحوّل الاسم ده لعنوان هو سيرفر الـ DNS.

في اللاب، الأجهزة كلها بتشاور على سيرفر DNS عنوانه 1.1.1.1. لما الجهاز يطلب اسم، بيسأل السيرفر، والسيرفر بيرد بالعنوان.

فيه حاجة تانية اسمها `ip host`: دي لستة أسماء بتحفظها على الراوتر نفسه. يعني الراوتر مش محتاج يسأل حد، هو عارف إن `server1` معناه العنوان الفلاني.

الفرق مهم: `ip host` محلي على الجهاز، والـ DNS سيرفر مشترك بيخدم الشبكة كلها.

ولو الأسماء مش بتتحول، أول حاجة تشوفها: الـ DNS server متحدد على الجهاز؟ والسيرفر نفسه متوصل؟ وفيه مسار افتراضي؟

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
