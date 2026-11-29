<img src="../Assets/Lab25-IPv6-Dual-Stack-By-Bx2.png">

# Lab 25 — IPv6 Dual-Stack Configuration on a Multi-LAN Router

## لاب 25 — تشغيل IPv4 و IPv6 مع بعض على راوتر متعدد الشبكات

> **Level:** Beginner · **Tool:** Cisco Packet Tracer · **Time:** 40 – 50 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

**Dual-Stack** معناها إن الجهاز بيتكلم IPv4 و IPv6 في نفس الوقت، على نفس الواجهة. مش بتختار واحد، الاتنين شغالين.

في اللاب ده راوتر واحد شايل تلات شبكات محلية، وكل شبكة هتاخد عنوان IPv4 وعنوان IPv6. والأجهزة كذلك. النتيجة إن الاتصال شغال بالطريقتين.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
   PC1 ── SW1 ── G0/0 ┐
   PC2 ── SW2 ── G0/1 ├── R1
   PC3 ── SW3 ── G0/2 ┘
```

| Device | Role | IPv4 | IPv6 |
|---|---|---|---|
| R1 G0/0 | بوابة LAN-1 | 192.168.1.1/24 | 2001:DB8:0:1::1/64 |
| R1 G0/1 | بوابة LAN-2 | 192.168.2.1/24 | 2001:DB8:0:2::1/64 |
| R1 G0/2 | بوابة LAN-3 | 192.168.3.1/24 | 2001:DB8:0:3::1/64 |
| PC1 | جهاز LAN-1 | 192.168.1.2/24 | 2001:DB8:0:1::2/64 |
| PC2 | جهاز LAN-2 | 192.168.2.2/24 | 2001:DB8:0:2::2/64 |
| PC3 | جهاز LAN-3 | 192.168.3.2/24 | 2001:DB8:0:3::2/64 |

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Turn on IPv6 routing**

```cisco
R1(config)#ipv6 unicast-routing
```

<div dir="rtl">

الأمر ده هو المفتاح. من غيره الراوتر بيعرف عناوين IPv6 على واجهاته، لكنه **مش بيمرر** باقات بين الشبكات. زي ما يكون عنده لغة بس مش عايز يتكلم.

</div>

**Step 2 — Confirm routing is on**

```cisco
R1#show ipv6 protocols
```

```text
IPv6 Routing Protocol is "connected"
IPv6 Routing Protocol is "static"
```

**Step 3 — Give each interface its IPv6 address**

```cisco
interface g0/0
 ipv6 address 2001:DB8:0:1::1/64
 ipv6 enable

interface g0/1
 ipv6 address 2001:DB8:0:2::1/64
 ipv6 enable

interface g0/2
 ipv6 address 2001:DB8:0:3::1/64
 ipv6 enable
```

<div dir="rtl">

أمر `ipv6 enable` بيعمل عنوان **link-local** تلقائي على الواجهة، وهو العنوان اللي بيستخدمه الراوتر للتواصل مع جيرانه على نفس الوصلة.

</div>

**Step 4 — Check every interface**

```cisco
R1#show ipv6 interface brief
```

```text
GigabitEthernet0/0    [up/up]
    FE80::...:1 (link-local)
    2001:DB8:0:1::1 (global)

GigabitEthernet0/1    [up/up]
    FE80::...:1 (link-local)
    2001:DB8:0:2::1 (global)

GigabitEthernet0/2    [up/up]
    FE80::...:1 (link-local)
    2001:DB8:0:3::1 (global)
```

**Step 5 — Configure the PCs**

```text
PC1: IPv4 192.168.1.2/24 gw 192.168.1.1
     IPv6 2001:DB8:0:1::2/64 gw 2001:DB8:0:1::1

PC2: IPv4 192.168.2.2/24 gw 192.168.2.1
     IPv6 2001:DB8:0:2::2/64 gw 2001:DB8:0:2::1

PC3: IPv4 192.168.3.2/24 gw 192.168.3.1
     IPv6 2001:DB8:0:3::2/64 gw 2001:DB8:0:3::1
```

**Step 6 — Test both stacks**

```text
PC1>ping 192.168.2.2
PC1>ping 2001:DB8:0:2::2
```

<div dir="rtl">

لو الاتنين نجحوا، يبقى الـ dual-stack شغال. لو IPv4 نجح وIPv6 فشل، شوف `ipv6 unicast-routing` الأول.

</div>

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| Dual-Stack | تشغيل البروتوكولين مع بعض |
| Global Unicast | عنوان IPv6 عام قابل للتوجيه |
| Link-Local | عنوان محلي على الوصلة بس |
| FE80::/10 | نطاق عناوين الـ link-local |
| unicast-routing | تمرير باقات IPv6 بين الشبكات |

___
<br>

# Quick Review

## مراجعة سريعة

**What does dual-stack mean?**
الجهاز أو الواجهة بتشتغل بـ IPv4 وIPv6 في نفس الوقت.

**Which command enables IPv6 routing on a Cisco router?**
`ipv6 unicast-routing`.

**Does an interface need both a link-local and a global address?**
الـ link-local بيتعمل تلقائي، والـ global انت اللي بتحطه.

**Why did IPv6 ping fail while IPv4 worked?**
غالبًا `ipv6 unicast-routing` مش مفعّل.

**What prefix length do these LANs use?**
/64، وهو الطول المعتاد في IPv6.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تنسى `ipv6 unicast-routing`.** العناوين موجودة والاتصال بين الشبكات مقطوع.

**2. تحط /128 بدل /64.** الجهاز مش هيعرف الشبكة كلها.

**3. تكتب العنوان باختصار غلط.** `::` مرة واحدة بس في العنوان.

**4. تنسى عنوان البوابة على الجهاز.** الجهاز بيكلم جيرانه ومش قادر يخرج.

**5. تفتكر إن IPv6 بيلغي IPv4.** الاتنين شغالين مع بعض في اللاب ده.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **One interface, two languages.**
>
> **واجهة واحدة بتتكلم لغتين.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

موضوع الـ dual-stack بسيط أكتر مما بيبان. تخيل إن الراوتر بيتكلم عربي وإنجليزي. لو حد كلمه بعربي يرد عربي، ولو بإنجليزي يرد إنجليزي. مفيش تعارض، هو بس بيعرف الاتنين.

في اللاب، كل واجهة بتاخد عنوان IPv4 وعنوان IPv6. الأجهزة كذلك. وبس.

بس فيه نقطة الناس بتقع فيها: الراوتر ممكن يكون عنده عناوين IPv6 وهو مش بيمرر باقات IPv6. الأمر `ipv6 unicast-routing` هو اللي بيخليه يمرر. من غيره هو زي موظف الاستقبال اللي عنده لستة أسماء بس مش عارف يوصل حد.

حاجة تانية: عنوان الـ link-local بيبدأ بـ FE80 وبيتعمل تلقائي. ده عنوان محلي على الوصلة بس، مش بيتوجه بره. الـ global هو اللي بيسافر.

والاختبار: ping على IPv4، وبعده ping على IPv6. لو الاتنين شغالين، خلصت.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
