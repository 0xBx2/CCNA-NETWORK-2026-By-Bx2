<img src="../Assets/Lab44-DAI-By-Bx2.png">

# Lab 44 — Dynamic ARP Inspection

## لاب 44 — الـ DAI: حماية الشبكة من تزوير الـ ARP

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 45 – 55 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

الـ ARP مبني على الثقة: أي جهاز يقدر يقول "أنا هو البوابة" والشبكة تصدق. ده **ARP spoofing**، وبيفتح الباب لهجوم **man-in-the-middle**.

الـ **Dynamic ARP Inspection (DAI)** بيفحص كل رسالة ARP ضد الـ DHCP snooping binding table. لو الرسالة مش مطابقة، بتتمنع.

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

<div dir="rtl">

اللاب ده بيكمل اللاب اللي فات: الـ DHCP snooping شغال والـ binding table موجودة. الـ DAI مش بيشتغل من غيرها.

</div>

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Confirm DHCP snooping is on**

```cisco
SW1#show ip dhcp snooping binding
```

```text
MacAddress         IpAddress        Lease(sec)  Type           VLAN  Interface
00:01:64:B2:1A:2B  192.168.1.11     86390       dhcp-snooping  1     FastEthernet0/1
```

**Step 2 — Enable DAI on the VLAN**

```cisco
SW1(config)#ip arp inspection vlan 1
```

**Step 3 — Trust the uplink**

```cisco
SW1(config)#interface g0/1
SW1(config-if)#ip arp inspection trust
```

<div dir="rtl">

نفس منطق الـ DHCP snooping: البورت اللي رايح للراوتر أو لسويتش تاني بياخد **trust**، لأن الـ ARP اللي جاي منه سليم. بورتات الأجهزة غير موثوقة.

</div>

**Step 4 — Rate limit on untrusted ports**

```cisco
SW1(config)#interface range f0/1 - 3
SW1(config-if-range)#ip arp inspection limit rate 15
```

<div dir="rtl">

الحد الافتراضي 15 رسالة في الثانية. لو جهاز بعت أكتر، البورت بيتقفل **err-disabled**. وده بيمنع هجوم **ARP flooding**.

</div>

**Step 5 — Verify**

```cisco
SW1#show ip arp inspection
show ip arp inspection interfaces
show ip arp inspection statistics
show ip arp inspection log
```

```text
Source Mac Validation   : Disabled
Destination Mac Validation : Disabled
IP Address Validation   : Disabled
Vlan  Configuration   ACL Match  Static ACL
  1   Enabled         No
Vlan  Forwarded  Dropped  DHCP Drops  ACL Drops
  1   124        3        3           0
```

**Step 6 — Recover from err-disable**

```cisco
SW1(config)#errdisable recovery cause arp-inspection
SW1(config)#errdisable recovery interval 300
```

<div dir="rtl">

البورت بيرجع لوحده بعد 5 دقائق. من غير الأمر ده لازم تدخل تعمله shutdown / no shutdown بنفسك.

</div>

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| DAI | فحص رسائل ARP ديناميكيًا |
| ARP Spoofing | انتحال عنوان بالـ ARP |
| Binding Table | جدول DHCP snooping |
| Trusted Port | بورت بيتخطى الفحص |
| err-disable | البورت مقفول بسبب مخالفة |

___
<br>

# Quick Review

## مراجعة سريعة

**What does DAI check ARP messages against?**
الـ DHCP snooping binding table.

**Why must DHCP snooping run first?**
لأن الـ DAI محتاج الـ binding table.

**Which ports are trusted?**
البورتات اللي رايحة لأجهزة البنية التحتية.

**What happens if a port exceeds the rate limit?**
بيتقفل err-disabled.

**Which command brings the port back automatically?**
`errdisable recovery cause arp-inspection`.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تشغل DAI من غير DHCP snooping.** مفيش جدول يفحص ضده.

**2. تنسى trust على الوصلات بين السويتشات.** الترافيك السليم بيتمنع.

**3. تنسى rate limit.** ARP flooding بيقفل البورت.

**4. تفتكر إن الأجهزة الثابتة بتشتغل عادي.** محتاجة **ARP ACL** يدوية.

**5. تنسى errdisable recovery.** البورتات هتفضل مقفولة.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **No binding, no ARP.**
>
> **مفيش سجل في الجدول، يبقى مفيش ARP.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

الـ ARP زي البواب اللي بيسأل "مين صاحب الشقة رقم كذا؟" وأي حد يقدر يقول "أنا". لو حد كذب، كل الرسائل بتروحله هو، وهو بيقراها ويبعتها تاني. وانت مش حاسس بحاجة.

الـ DAI بيمنع ده: السويتش عنده كشف بأسماء السكان الحقيقيين (الـ DHCP snooping binding table). أي رسالة ARP مش مطابقة للكشف بتترمي.

عشان كده الـ DHCP snooping لازم يكون شغال الأول. مفيش كشف، مفيش فحص.

والبورتات اللي رايحة للبنية التحتية بتاخد trust، عشان الترافيك السليم ما يتمنعش.

ولو حد فضل يبعت رسائل كتير، البورت بيتقفل لوحده. وتقدر تخليه يرجع تلقائي بعد 5 دقائق.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
