<img src="../Assets/Lab46-GRE-Tunnels-By-Bx2.png">

# Lab 46 — GRE Tunnels

## لاب 46 — الـ GRE Tunnels: نفق بين مكتبين

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 45 – 55 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

مكتبين بعيدين، كل واحد ليه شبكة خاصة، ومفيش بينهم غير الإنترنت. الشبكات الخاصة مش بتتوجه على الإنترنت. الحل: **GRE tunnel**، وهو وصلة افتراضية بتلف الباقة الأصلية جوه باقة تانية تعدي على الإنترنت.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
 Office A                                      Office B
 10.0.1.0/24                                   10.0.2.0/24
   PC1 ── SW1 ── R1 ── SPR1 ═ Provider ═ SPR2 ── R2 ── SW2 ── PC2
                  .2  100.0.0.0/30         200.0.0.0/30  .2

          R1 Tunnel0 192.168.1.1 ◄── GRE ──► 192.168.1.2 R2 Tunnel0
```

| Device | Interface | Address |
|---|---|---|
| R1 | G0/0/0 | 100.0.0.2/30 (gateway 100.0.0.1) |
| R2 | G0/0/0 | 200.0.0.2/30 (gateway 200.0.0.1) |
| R1 | Tunnel0 | 192.168.1.1/30 |
| R2 | Tunnel0 | 192.168.1.2/30 |
| PC1 / PC2 | NIC | 10.0.1.100 / 10.0.2.100 |

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — The underlay (real network)**

```cisco
R1(config)#ip route 0.0.0.0 0.0.0.0 100.0.0.1
R2(config)#ip route 0.0.0.0 0.0.0.0 200.0.0.1
```

<div dir="rtl">

الـ **underlay** هي الشبكة الحقيقية. لازم R1 يوصل لعنوان R2 الخارجي قبل ما تعمل النفق.

</div>

**Step 2 — Build the tunnel on R1**

```cisco
R1(config)#interface tunnel 0
R1(config-if)#ip address 192.168.1.1 255.255.255.252
R1(config-if)#tunnel source g0/0/0
R1(config-if)#tunnel destination 200.0.0.2
```

**Step 3 — Build the tunnel on R2**

```cisco
R2(config)#interface tunnel 0
R2(config-if)#ip address 192.168.1.2 255.255.255.252
R2(config-if)#tunnel source g0/0/0
R2(config-if)#tunnel destination 100.0.0.2
```

<div dir="rtl">

الـ source عندك هو الـ destination عند التاني، والعكس.

</div>

**Step 4 — Route the offices through the tunnel**

```cisco
R1(config)#ip route 10.0.2.0 255.255.255.0 192.168.1.2
R2(config)#ip route 10.0.1.0 255.255.255.0 192.168.1.1
```

**Step 5 — Verify**

```cisco
R1#show interfaces tunnel 0
R1#ping 192.168.1.2
R1#show ip route
```

```text
Tunnel0 is up, line protocol is up
Tunnel protocol/transport GRE/IP
```

```text
PC1>ping 10.0.2.100
Reply from 10.0.2.100: bytes=32 time=2ms TTL=126
```

<div dir="rtl">

لو عملت `traceroute` من PC1 لـ PC2 هتلاقي النفق كأنه خطوة واحدة، رغم إن الباقة بتعدي على كذا راوتر للمزود.

</div>

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| GRE | بروتوكول تغليف باقات جوه باقات |
| Tunnel | وصلة افتراضية |
| Underlay | الشبكة الحقيقية تحت النفق |
| Overlay | الشبكة الافتراضية فوقها |
| Tunnel Source / Destination | بداية ونهاية النفق |

___
<br>

# Quick Review

## مراجعة سريعة

**What does GRE do?**
بيغلف باقة جوه باقة تانية عشان تعدي شبكة مش بتفهمها.

**What must work before the tunnel?**
الـ underlay: الاتصال بين العنوانين الحقيقيين.

**Does GRE encrypt traffic?**
لأ، بيغلف بس. للتشفير محتاج IPsec فوقه.

**What does R1's destination equal on R2?**
الـ source بتاع R2 نفسه.

**Why add routes through the tunnel?**
عشان الراوتر يعرف إن شبكة المكتب التاني ورا النفق.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تعمل النفق قبل ما الـ underlay يشتغل.** النفق يفضل down.

**2. تعكس الـ source والـ destination.**

**3. تنسى المسارات عبر النفق.** النفق شغال والترافيك مش بيدخله.

**4. تفتكر إن GRE بيشفر.** مش بيشفر.

**5. تحط عنوان النفق في نفس شبكة الـ LAN.**

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **Wrap it, send it, unwrap it. GRE is a pipe, not a lock.**
>
> **غلّف وابعت وفك. الـ GRE أنبوبة مش قفل.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

تخيل إنك عايز تبعت جواب لصاحبك بس البريد مش بيقبل العنوان الداخلي بتاعك. الحل: تحط جوابك في ظرف تاني عليه عنوان البريد العام. ده الـ GRE.

الباقة الأصلية بتتحط جوه باقة جديدة عنوانها عام، فتعدي على الإنترنت عادي. وعند المكتب التاني الراوتر يفتح الظرف ويطلع الجواب.

الشرط الأول: الراوترين لازم يوصلوا لبعض على الإنترنت (الـ underlay). التاني: كل واحد يعرف إن شبكة التاني ورا النفق.

وخد بالك: GRE مش بيشفر، أي حد يقدر يفتح الظرف. لو عايز سرية، حط IPsec فوقه.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
