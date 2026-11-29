<img src="../Assets/Lab45-STP-HSRP-Sync-By-Bx2.png">

# Lab 45 — STP and HSRP Synchronization

## لاب 45 — مزامنة الـ STP مع الـ HSRP

> **Level:** Advanced · **Tool:** Cisco Packet Tracer · **Time:** 55 – 70 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

عندك سويتشين في الـ distribution، وبتوزع الحمل بينهم: VLAN 10 يشتغل على الأول، وVLAN 20 على التاني. لازم **الـ STP root والـ HSRP active يكونوا نفس الجهاز** لكل VLAN، وإلا الترافيك بيلف لفة زيادة على الوصلة بين السويتشين.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
              G1/0/3
   DSW1 ================= DSW2
    |  \                 /  |
 G1/0/1 \ G1/0/2  G1/0/2/  G1/0/1
    |    \           /     |
   G0/1   \         /    G0/1
    |                      |
   ASW1                  ASW2
    |                      |
   PC1 (VLAN 10)        PC2 (VLAN 20)
   10.0.10.10           10.0.20.10
```

| VLAN | Preferred | SVI DSW1 | SVI DSW2 | Virtual IP |
|---|---|---|---|---|
| 10 | DSW1 | 10.0.10.1 | 10.0.10.2 | 10.0.10.254 |
| 20 | DSW2 | 10.0.20.1 | 10.0.20.2 | 10.0.20.254 |

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — HSRP for VLAN 10 (DSW1 active)**

```cisco
DSW1(config)#interface vlan 10
DSW1(config-if)#standby 1 ip 10.0.10.254
DSW1(config-if)#standby 1 priority 110
DSW1(config-if)#standby 1 preempt

DSW2(config)#interface vlan 10
DSW2(config-if)#standby 1 ip 10.0.10.254
DSW2(config-if)#standby 1 priority 100
DSW2(config-if)#standby 1 preempt
```

**Step 2 — HSRP for VLAN 20 (DSW2 active)**

```cisco
DSW1(config)#interface vlan 20
DSW1(config-if)#standby 2 ip 10.0.20.254
DSW1(config-if)#standby 2 priority 100
DSW1(config-if)#standby 2 preempt

DSW2(config)#interface vlan 20
DSW2(config-if)#standby 2 ip 10.0.20.254
DSW2(config-if)#standby 2 priority 110
DSW2(config-if)#standby 2 preempt
```

**Step 3 — Make STP root match HSRP active**

```cisco
DSW1(config)#spanning-tree vlan 10 root primary
DSW1(config)#spanning-tree vlan 20 root secondary

DSW2(config)#spanning-tree vlan 20 root primary
DSW2(config)#spanning-tree vlan 10 root secondary
```

<div dir="rtl">

كده الجهاز اللي هو الـ root لـ VLAN معين هو نفسه الـ HSRP active لنفس الـ VLAN. الترافيك بيروح من الـ access للبوابة على أقصر طريق.

</div>

**Step 4 — Verify**

```cisco
DSW1#show standby brief
DSW1#show spanning-tree vlan 10
DSW2#show spanning-tree vlan 20
```

```text
Interface   Grp  Pri P State   Active    Standby   Virtual IP
Vl10        1    110 P Active  local     10.0.10.2 10.0.10.254
Vl20        2    100 P Standby 10.0.10.2 local     10.0.20.254
```

**Step 5 — Failure test**

```cisco
DSW1(config)#interface vlan 10
DSW1(config-if)#shutdown
```

<div dir="rtl">

شوف DSW2 هيبقى Active لـ VLAN 10، وPC1 لسه بيعمل ping للبوابة. بعد `no shutdown` DSW1 هيرجع بفضل **preempt**.

</div>

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| Root Bridge | السويتش المرجعي في الـ STP |
| HSRP Active | الراوتر اللي بيشيل الشغل |
| Load Balancing per VLAN | توزيع الحمل بين VLANs |
| root primary / secondary | تحديد الـ root الأساسي والاحتياطي |
| Preempt | استرجاع الدور بعد الرجوع |

___
<br>

# Quick Review

## مراجعة سريعة

**Why align STP root and HSRP active?**
عشان الترافيك مايلفش لفة زيادة بين السويتشين.

**How is load shared between the two switches?**
كل VLAN ليه active مختلف.

**Which command makes a switch the STP root?**
`spanning-tree vlan X root primary`.

**What does preempt do?**
بيرجع الأعلى أولوية لدور الـ active.

**Which command shows HSRP state briefly?**
`show standby brief`.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تخلي الـ root في جهاز والـ active في الجهاز التاني.** ترافيك بيلف على الوصلة بينهم.

**2. تنسى preempt.** الجهاز اللي رجع مش بياخد دوره.

**3. تحط نفس رقم group على الـ VLANs.** كل VLAN ليه group لوحده.

**4. تنسى secondary.** لو الـ root وقع، الاختيار عشوائي.

**5. تعمل المزامنة لـ VLAN واحد وتنسى التاني.**

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **Same switch is root and gateway, per VLAN.**
>
> **نفس السويتش هو الـ root والبوابة، لكل VLAN.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

تخيل مبنى فيه مدخلين. الناس في الدور الأول المفروض تدخل من المدخل A، وفي التاني من B. لو الناس في الدور الأول بتروح للمدخل A بس البواب الفعلي قاعد في B، هيلفوا لفة طويلة.

نفس الكلام هنا. الـ STP بيقرر الطريق الأقصر لـ root، والـ HSRP بيقرر مين البوابة. لو الاتنين في جهاز واحد، الترافيك بيمشي مباشر. لو اتفرقوا، بيلف على الوصلة بين السويتشين.

عشان كده بنحط الـ root والـ active لنفس الـ VLAN في نفس الجهاز، وبنوزع الـ VLANs بين الجهازين عشان الحمل يتقسم.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
