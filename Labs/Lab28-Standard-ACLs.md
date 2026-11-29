<img src="../Assets/Lab28-Standard-ACLs-By-Bx2.png">

# Lab 28 — OSPF Routing with Standard ACLs: Policy Enforcement

## لاب 28 — الـ OSPF مع الـ Standard ACL: تطبيق السياسات

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 50 – 60 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

شبكة شغالة بـ OSPF وكل حاجة بتوصل كل حاجة. بعدين بيطلب منك تمنع شبكة معينة من الوصول لشبكة معينة، من غير ما توقف باقي الشبكة.

الأداة هنا هي **Standard ACL**، وهي بتبص على **source IP** بس. مفيش destination، مفيش port. عشان كده مكان وضعها مهم جدًا.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
   PC1 PC2 ── G0/0 ── R1 ── S0/0/0 ── R2 ── G0/0 ── SRV1
   PC3 PC4 ── G0/1 ──        203.113.0.0/30      └─ G0/1 ── SRV2
```

| Device | Interface | IP | Subnet |
|---|---|---|---|
| R1 | G0/0 | 172.16.1.254 | 172.16.1.0/24 |
| R1 | G0/1 | 172.16.2.254 | 172.16.2.0/24 |
| R1 | S0/0/0 | 203.113.0.1 | 203.113.0.0/30 |
| R2 | G0/0 | 192.168.1.254 | 192.168.1.0/24 |
| R2 | G0/1 | 192.168.2.254 | 192.168.2.0/24 |
| PC1 / PC2 | Fa0 | 172.16.1.1 / .2 | 172.16.1.0/24 |
| PC3 / PC4 | Fa0 | 172.16.2.1 / .2 | 172.16.2.0/24 |
| SRV1 / SRV2 | Fa0 | 192.168.1.100 / 192.168.2.100 | شبكات R2 |

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Get OSPF working first**

```cisco
! R1
router ospf 1
 router-id 1.1.1.1
 network 172.16.1.0 0.0.0.255 area 0
 network 172.16.2.0 0.0.0.255 area 0
 network 203.113.0.0 0.0.0.3 area 0
 passive-interface g0/0
 passive-interface g0/1
```

```cisco
! R2
router ospf 1
 router-id 2.2.2.2
 network 203.113.0.0 0.0.0.3 area 0
 network 192.168.1.0 0.0.0.255 area 0
 network 192.168.2.0 0.0.0.255 area 0
 passive-interface g0/0
 passive-interface g0/1
```

**Step 2 — Allow only two hosts out**

```cisco
access-list 3 permit 172.16.1.1    ! PC1
access-list 3 permit 172.16.2.1    ! PC3
access-list 3 deny any
```

```cisco
interface s0/0/0
 ip access-group 3 out
```

**Step 3 — Block one whole segment**

```cisco
access-list 1 deny 172.16.1.0 0.0.0.255
access-list 1 permit any
```

```cisco
interface g0/1
 ip access-group 1 in
```

**Step 4 — Named standard ACL (same idea, better names)**

```cisco
ip access-list standard TENANT2-BLOCK
 deny 172.16.2.0 0.0.0.255
 permit any
```

```cisco
interface g0/1
 ip access-group TENANT2-BLOCK in
```

**Step 5 — Verify**

```cisco
R1#show ip access-lists
show ip interface s0/0/0
```

<div dir="rtl">

في `show ip interface` هتلاقي سطر **Outgoing access list is 3**. لو مش موجود، يبقى الـ ACL مش متطبق على الواجهة.

</div>

___
<br>

# Where to Put a Standard ACL

## مكان الـ Standard ACL

<div dir="rtl">

الـ standard ACL بتبص على المصدر بس، ومش بتعرف الوجهة. عشان كده لو حطيتها قريب من المصدر هتمنع الجهاز من كل حاجة، مش من الوجهة اللي انت عايزها.

القاعدة: **الـ standard ACL تتوضع أقرب ما يمكن من الوجهة**. والـ extended تتوضع أقرب ما يمكن من المصدر.

</div>

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| Standard ACL | فلتر بالمصدر فقط، أرقام 1-99 |
| Extended ACL | فلتر بالمصدر والوجهة والبورت، 100-199 |
| Wildcard Mask | عكس القناع |
| Implicit Deny | رفض كل الباقي في آخر القائمة |
| access-group | تطبيق الـ ACL على واجهة |

___
<br>

# Quick Review

## مراجعة سريعة

**What does a standard ACL match on?**
الـ source IP بس.

**Where should a standard ACL be placed?**
قريب من الوجهة.

**What is at the end of every ACL, even if you don't write it?**
`deny any`.

**Which direction did we apply the ACL on s0/0/0?**
out، يعني على الباقات الخارجة.

**Why use a named ACL?**
أسهل في التعديل والقراءة، وتقدر تحذف سطر معين برقمه.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تحط standard ACL قريب من المصدر.** بتمنع كل حاجة مش وجهة واحدة.

**2. تنسى `permit any`.** الـ implicit deny بيقفل كل حاجة.

**3. تحط الـ ACL على الواجهة الغلط أو الاتجاه الغلط.**

**4. تحسب الـ wildcard زي القناع.** `0.0.0.255` لشبكة /24.

**5. تنسى إن الـ ACL بيشتغل على الباقات الماشية في الواجهة بس، مش على باقات الراوتر نفسه.**

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **Standard ACL filters the source, so put it near the destination.**
>
> **الـ standard ACL بتبص على المصدر، فحطها قريب من الوجهة.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

تخيل بوابة أمن في عمارة. لو حطيت الأمن على باب العمارة وقلتله "ممنوع فلان يدخل" هتمنعه من كل الشقق. لكن لو حطيته على باب شقة معينة، هتمنعه من الشقة دي بس.

ده بالظبط الفرق بين standard و extended. الـ standard بتعرف المصدر بس، فمش عارفة تفرق بين الشقق. عشان كده لازم تحطها قريب من الوجهة.

في اللاب عملنا حاجتين: منعنا شبكة كاملة (172.16.1.0/24) من الوصول لشبكة تانية، وسمحنا لجهازين بس بالخروج من الواجهة التسلسلية.

الترتيب مهم جدًا: أول سطر بيتم فحصه الأول. لو حطيت `permit any` قبل `deny`، الـ deny مش هيتنفذ أبدًا.

وكل ACL بيفضل فيه `deny any` في الآخر مخفي. لو مش كاتب `permit any`، كل حاجة هتتقفل.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
