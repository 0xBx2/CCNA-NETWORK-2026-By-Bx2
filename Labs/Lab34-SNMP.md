<img src="../Assets/Lab34-SNMP-By-Bx2.png">

# Lab 34 — SNMP Fundamentals, MIB Queries, and Remote Device Management

## لاب 34 — أساسيات الـ SNMP وقراءة الـ MIB والإدارة عن بعد

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 45 – 55 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

مش معقول تفتح كل جهاز عشان تعرف حالته. **SNMP** بيخليك تسأل الجهاز عن معلوماته من مكان واحد.

المدير (**manager**) بيسأل الوكيل (**agent**) عن قيمة معينة، والوكيل بيرد. القيم دي متخزنة في قاعدة اسمها **MIB**، وكل قيمة ليها عنوان اسمه **OID**.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
   PC1 (SNMP Manager) ── SW1 ── R1 (SNMP Agent)
                            192.168.1.254/24
```

| Device | Interface | IP | Role |
|---|---|---|---|
| R1 | G0/0 | 192.168.1.254/24 | SNMP agent |
| PC1 | Fa0 | 192.168.1.1/24 | SNMP manager |
| SW1 | - | - | توصيل LAN |

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Create communities**

```cisco
R1(config)#snmp-server community Cisco1 RO
R1(config)#snmp-server community Cisco2 RW
```

```cisco
R1(config)#do show running-config | section snmp
snmp-server community Cisco1 RO
snmp-server community Cisco2 RW
```

<div dir="rtl">

الـ **community** زي كلمة سر بتتشارك بين المدير والوكيل. **RO** قراءة بس، و**RW** قراءة وكتابة. في الإنتاج استخدم أسماء قوية، مش Cisco1 و Cisco2.

</div>

**Step 2 — Ask for the hostname**

```text
OID: 1.3.6.1.2.1.1.5.0
```

```cisco
R1(config)#snmp-server location Cairo-DC
R1(config)#snmp-server contact netops@bx2.lab
R1(config)#snmp-server host 192.168.1.1 version 2c Cisco1
```

<div dir="rtl">

OID بتاع اسم الجهاز هو `1.3.6.1.2.1.1.5.0`. من الـ PC تقدر تقرأه بأداة SNMP، والرد بيرجع باسم الراوتر.

</div>

**Step 3 — Send traps**

```cisco
R1(config)#snmp-server enable traps
R1(config)#snmp-server host 192.168.1.1 version 2c Cisco1
```

<div dir="rtl">

الفرق بين **poll** و **trap**: الـ poll انت اللي بتسأل، والـ trap الجهاز نفسه بيبعتلك لما يحصل حدث مهم، زي واجهة وقعت.

</div>

**Step 4 — Restrict who can query**

```cisco
R1(config)#access-list 10 permit 192.168.1.1
R1(config)#snmp-server community Cisco1 RO 10
```

**Step 5 — Verify from the router side**

```cisco
R1#show snmp
show snmp community
show snmp stats
```

```text
Chassis: BX2R1
0 SNMP packets input
```

**Step 6 — Verify from the manager**

<div dir="rtl">

من الـ PC، استخدم أداة SNMP في Packet Tracer واطلب OID اسم الجهاز. الرد لازم يكون `BX2R1`. جرّب بعدها OID التاني `1.3.6.1.2.1.1.1.0` وهيرجعلك وصف الجهاز.

</div>

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| SNMP | بروتوكول إدارة الأجهزة |
| Community | كلمة سر مشتركة |
| MIB | قاعدة بيانات المعلومات |
| OID | عنوان القيمة داخل الـ MIB |
| Trap | تنبيه يبعته الجهاز لوحده |
| RO / RW | قراءة فقط / قراءة وكتابة |

___
<br>

# Quick Review

## مراجعة سريعة

**What is the difference between RO and RW?**
RO قراءة بس، RW قراءة وكتابة.

**Which OID gives the device hostname?**
`1.3.6.1.2.1.1.5.0`.

**What is a trap?**
رسالة بيبعتها الجهاز لما يحصل حدث، من غير ما حد يسأل.

**Why restrict SNMP with an ACL?**
عشان محدش غريب يقدر يقرأ أو يغير إعدادات الجهاز.

**Which command shows SNMP settings?**
`show snmp`.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تستخدم community ضعيفة زي public.** أي حد يقدر يقرأ الشبكة.

**2. تفتح RW لكل الشبكة.** خطر كبير.

**3. تخلط بين poll و trap.** الأول سؤال، والتاني تنبيه.

**4. تنسى ACL.** الـ SNMP من غير قيود باب مفتوح.

**5. تفتكر إن SNMP بيمرر ترافيك.** هو للإدارة والمراقبة بس.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **Ask the device, or let it tell you.**
>
> **اسأل الجهاز، أو سيبه هو يقولك.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

تخيل عندك عمارة فيها 30 شقة، ومحتاج تعرف حالة كل شقة. مش معقول تطلع كل دور وتخبط. فيه نظام مراقبة بيقولك كل حاجة من شاشة واحدة.

الـ SNMP هو النظام ده. الجهاز عنده قاعدة معلومات (**MIB**)، وكل معلومة فيها ليها عنوان (**OID**). انت بتسأل عن العنوان، والجهاز بيرد.

كلمة السر اسمها **community**. لو **RO** يبقى قراءة بس، ولو **RW** يبقى تقدر تغير إعدادات كمان. وطبعًا RW على شبكة مفتوحة = كارثة.

فيه طريقتين: إما انت اللي تسأل (**poll**)، أو الجهاز يبعتلك لوحده لما يحصل مشكلة (**trap**). التانية أهم في المراقبة الحقيقية، لأنك مش هتقعد تسأل كل ثانية.

وقاعدة أمان: حدد مين يقدر يسأل بـ ACL. الـ SNMP من غير قيود زي باب مفتوح على الشارع.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
