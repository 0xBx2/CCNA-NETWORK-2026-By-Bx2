<img src="../Assets/Lab23-OSPF-Troubleshooting-By-Bx2.png">

# Lab 23 — OSPF Troubleshooting: Serial Links, Neighbor Failures, and Missing Routes

## لاب 23 — حل مشاكل الـ OSPF: الوصلات التسلسلية وفشل الجيران والمسارات الناقصة

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 50 – 60 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

الـ OSPF مش بيكدب. لو المسار مش موجود، يبقى فيه حاجة مظبوطة غلط في مكان ما. اللاب ده بيعلمك تدور على السبب بالترتيب: الوصلة نفسها، بعدين الجيران، بعدين الشبكة المعلنة، وأخيرًا المسار في جدول التوجيه.

هتلاقي وصلات **Serial**، وده اللي بيخلي اللاب واقعي: الوصلة التسلسلية ليها أوامر زيادة زي `clock rate`، ولو نسيتها الجانب التاني مش هيشتغل خالص.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
   PC1 ── SW1 ── R1 ══S0/0/0══ R2 ── SW3 ── R4
                   │              │
                 Lo0            G0/0
                                   │
                                  R5 ══ ISP
   PC2 ── SW2 ── R3 ── G0/1 ── R2
```

| Device | Interfaces | IP |
|---|---|---|
| R1 | G0/0، S0/0/0، Lo0 | 10.0.1.254/24، 192.168.12.1/30، 1.1.1.1/32 |
| R2 | S0/0/0، G0/0، G0/1، Lo0 | 192.168.12.2/30، 192.168.245.1/29، 192.168.34.2/30، 2.2.2.2/32 |
| R3 | G0/0، G0/1، Lo0 | 10.0.2.254/24، 192.168.34.1/30، 3.3.3.3/32 |
| R4 | G0/0، G0/1، Lo0 | 192.168.245.2/29، 192.168.34.2/30، 4.4.4.4/32 |
| R5 | G0/0، S0/0/0، Lo0 | 192.168.245.3/29، 203.0.113.2/30، 5.5.5.5/32 |
| PC1 | - | 10.0.1.2/24، gateway 10.0.1.254 |
| PC2 | - | 10.0.2.2/24، gateway 10.0.2.254 |

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Bring up the serial link (both sides, DCE gives the clock)**

```cisco
! R1 (DCE side)
interface s0/0/0
 ip address 192.168.12.1 255.255.255.252
 clock rate 128000
 no shutdown

! R2 (DTE side)
interface s0/0/0
 ip address 192.168.12.2 255.255.255.252
 no shutdown
```

**Step 2 — OSPF on R1 and R2**

```cisco
! R1
router ospf 1
 network 10.0.1.0 0.0.0.255 area 0
 network 192.168.12.0 0.0.0.3 area 0
 passive-interface loopback0

! R2
router ospf 1
 network 192.168.12.0 0.0.0.3 area 0
 network 192.168.245.0 0.0.0.7 area 0
 network 192.168.34.0 0.0.0.3 area 0
 passive-interface loopback0
```

**Step 3 — Check the neighbor**

```cisco
R1#show ip ospf neighbor
```

```text
Neighbor ID     Pri   State           Dead Time   Address         Interface
2.2.2.2          1   FULL/DR         00:00:31    192.168.12.2    Serial0/0/0
```

<div dir="rtl">

الحالة لازم تكون **FULL**. لو لقيت **INIT** أو **EXSTART**، المشكلة في الـ MTU أو في المصادقة. لو مفيش سطر خالص، المشكلة في الوصلة أو في الشبكة المعلنة.

</div>

**Step 4 — Check the interface state and cost**

```cisco
R2#show ip ospf interface brief
```

```text
Interface    PID  Area     IP Address/Mask       Cost  State
Gig0/0       1    0        192.168.245.1/29      1     BDR
Se0/0/0      1    0        192.168.12.2/30       64    POINT-TO-POINT
```

<div dir="rtl">

الوصلة التسلسلية تكلفتها **64**، لأن سرعتها الافتراضية 1544 كيلو. ده طبيعي ومش مشكلة.

</div>

**Step 5 — Find the missing route**

```cisco
R2#show ip route 10.0.2.0
```

<div dir="rtl">

لو ظهرت "Network not in table"، يبقى الشبكة دي مش معلنة من الراوتر اللي شايلها. روح لـ R3 واعلنها:

</div>

```cisco
R3(config)#router ospf 1
R3(config-router)#network 10.0.2.0 0.0.0.255 area 0
```

**Step 6 — Confirm who is advertising what**

```cisco
R3#show ip protocols
show ip ospf database
```

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| Neighbor State | حالة الجار (DOWN / INIT / FULL) |
| Serial Link | وصلة تسلسلية |
| Clock Rate | تردد الساعة على طرف DCE |
| Passive Interface | واجهة مش بتكلم OSPF |
| Missing Route | مسار مش موجود في الجدول |
| Wildcard Mask | عكس القناع |

___
<br>

# Quick Review

## مراجعة سريعة

**What is the most common reason two OSPF routers never become neighbors on a serial link?**
نسيان `no shutdown` أو `clock rate` على طرف الـ DCE.

**Which neighbor state tells you the relationship is complete?**
**FULL**.

**The neighbor is up but a LAN route is missing. Where do you look?**
في إعلان الشبكة على الراوتر اللي شايلها.

**Why is serial cost 64?**
لأن السرعة الافتراضية 1544 كيلو، و100000 ÷ 1544 ≈ 64.

**What does passive-interface do?**
بيمنع إرسال رسائل OSPF على الواجهة، لكن الشبكة تفضل معلنة.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تنسى clock rate.** الوصلة تفضل down والجيران مش هيتكوّنوا.

**2. تحط wildcard غلط.** `0.0.0.255` لشبكة /24، و`0.0.0.3` لشبكة /30.

**3. تعمل passive-interface على الواجهة اللي فيها الجار.** الجيران بيقعوا.

**4. تعلن شبكة مش موجودة أصلًا.** OSPF مش بيعلن حاجة مش في الجدول.

**5. تدور على المشكلة في OSPF وهي في الكابل أو الـ shutdown.**

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **Troubleshoot in order: link, neighbor, network, route.**
>
> **صلح بالترتيب: الوصلة، الجار، الشبكة، المسار.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

تخيل إنك بتدور على حاجة ضايعة في البيت. مش بتبدأ من الأوضة الأخيرة، بتبدأ من الباب. الـ OSPF نفس الحكاية.

أول حاجة: الوصلة شغالة؟ `show ip interface brief`. لو down، يبقى الكابل أو `no shutdown` أو `clock rate` لو الوصلة serial. الوصلة التسلسلية ليها طرف اسمه DCE وهو اللي بيدي الساعة، ولو الطرف ده مديش `clock rate` مفيش نبضات ومفيش اتصال.

تاني حاجة: الجيران موجودين؟ `show ip ospf neighbor`. لو الحالة **FULL** يبقى تمام. لو **INIT** يبقى سامع رسائل ومش قادر يرد. لو مفيش سطر، يبقى الشبكة مش معلنة أو في اختلاف في المنطقة.

تالت حاجة: الشبكة معلنة؟ `show ip ospf database` و`show ip protocols` بيقولك كل راوتر معلن إيه. لو الشبكة مش موجودة، اعلنها.

رابع حاجة: المسار في الجدول؟ `show ip route`. لو الشبكة معلنة والجار FULL والمسار لسه ناقص، شوف التكلفة، يمكن فيه طريق تاني أرخص.

الترتيب ده بيوفر وقت كبير. أغلب الناس بتبدأ من OSPF وهي المشكلة في كابل.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
