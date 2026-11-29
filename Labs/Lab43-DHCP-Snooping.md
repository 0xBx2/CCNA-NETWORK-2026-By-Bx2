<img src="../Assets/Lab43-DHCP-Snooping-By-Bx2.png">

# Lab 43 — DHCP Snooping

## لاب 43 — الـ DHCP Snooping: حماية الشبكة من سيرفر مزيف

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 45 – 55 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

أي حد يوصل سيرفر DHCP مزيف على الشبكة يقدر يديك بوابة غلط ويسرق ترافيكك. ده اسمه **DHCP spoofing**.

الـ **DHCP Snooping** بيمنع ده: السويتش بيفرق بين البورتات الموثوقة (اللي جاي منها السيرفر الحقيقي) والبورتات غير الموثوقة (اللي بتوصلها الأجهزة)، وبيسمح بردود DHCP من الموثوقة بس.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
                          PC1
                           |
                          F0/1
                           |
R1 (DHCP) ── G0/2 SW1 G0/1 ── G0/1 SW2 ── F0/2 ── PC2
                           |
                          F0/3
                           |
                          PC3

            192.168.1.0/24
```

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — DHCP server on R1**

```cisco
R1(config)#ip dhcp excluded-address 192.168.1.1 192.168.1.10
R1(config)#ip dhcp pool POOL1
R1(dhcp-config)#network 192.168.1.0 255.255.255.0
R1(dhcp-config)#default-router 192.168.1.1
R1(dhcp-config)#dns-server 8.8.8.8
```

**Step 2 — Enable DHCP snooping on SW1**

```cisco
SW1(config)#ip dhcp snooping
SW1(config)#ip dhcp snooping vlan 1
```

<div dir="rtl">

الأمر الأول بيفعّل الخاصية، والتاني بيحدد الـ VLAN. من غير الاتنين مفيش حماية.

</div>

**Step 3 — Mark the trusted port**

```cisco
SW1(config)#interface g0/2
SW1(config-if)#ip dhcp snooping trust
```

<div dir="rtl">

البورت اللي رايح لسيرفر DHCP الحقيقي هو الوحيد اللي بياخد **trust**. كل البورتات التانية غير موثوقة افتراضيًا، ومش بتقبل ردود DHCP.

</div>

**Step 4 — Limit the rate on untrusted ports**

```cisco
SW1(config)#interface range f0/1 - 3
SW1(config-if-range)#ip dhcp snooping limit rate 10
```

<div dir="rtl">

الحد ده بيمنع **DHCP starvation**: حد يبعت آلاف الطلبات ويستنزف الـ pool. 10 طلبات في الثانية كفاية جدًا لجهاز عادي.

</div>

**Step 5 — Verify**

```cisco
SW1#show ip dhcp snooping
show ip dhcp snooping binding
show ip dhcp snooping statistics
```

```text
Switch DHCP snooping is enabled
DHCP snooping is configured on the following VLANs:
1
Interface        Trusted    Rate limit (pps)
G0/2             yes        unlimited
F0/1             no         10
```

<div dir="rtl">

الـ **binding table** هو اللي بيحفظ مين أخد أنهي عنوان على أنهي بورت. الجدول ده أساس الـ DAI بعد كده.

</div>

**Step 6 — Option 82 (adds switch info to the request)**

```cisco
SW1(config)#ip dhcp snooping information option
```

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| DHCP Snooping | فلترة رسائل DHCP على السويتش |
| Trusted Port | بورت بيقبل ردود DHCP |
| Binding Table | جدول العناوين والبورتات |
| Starvation Attack | استنزاف الـ pool بطلبات وهمية |
| Option 82 | معلومات السويتش جوه الطلب |

___
<br>

# Quick Review

## مراجعة سريعة

**What does DHCP snooping protect against?**
سيرفر DHCP مزيف واستنزاف الـ pool.

**Which port gets trusted?**
البورت اللي رايح لسيرفر DHCP الحقيقي.

**What does the binding table record?**
MAC، IP، VLAN، والبورت لكل جهاز.

**What does the rate limit prevent?**
DHCP starvation.

**What is option 82?**
معلومات إضافية عن البورت والسويتش بتتحط في الطلب.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تنسى `ip dhcp snooping vlan`.** الخاصية مش هتشتغل على الـ VLAN.

**2. تعمل trust على بورت غلط.** سيرفر مزيف هيبقى موثوق.

**3. تنسى الـ rate limit.** الشبكة معرضة للـ starvation.

**4. تفتكر إن snooping بيشتغل من غير DHCP server شغال.**

**5. تنسى إن الأجهزة الثابتة مش بتظهر في الـ binding table.**

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **Only the trusted port may answer DHCP.**
>
> **البورت الموثوق بس هو اللي يرد على DHCP.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

تخيل إن حد فتح بوثة مزيفة جنب البوثة الحقيقية وبيوزع عناوين غلط. الناس بتاخد منه وهي مش واخدة بالها.

الـ DHCP Snooping بيحط بوابة أمن: بورت واحد بس (اللي رايح للسيرفر الحقيقي) مسموح له يرد. أي بورت تاني يحاول يرد على DHCP بيتقفل.

وفيه هجوم تاني اسمه starvation: حد يبعت طلبات كتير وياخد كل العناوين، والباقي مش هيلاقي. الـ rate limit بيحل ده.

والنتيجة الأهم: الـ binding table. جدول فيه مين أخد أنهي IP على أنهي بورت. الجدول ده هو اللي الـ DAI بعد كده بيشتغل عليه.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
