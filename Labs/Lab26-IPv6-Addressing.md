<img src="../Assets/Lab26-IPv6-Addressing-By-Bx2.png">

# Lab 26 — IPv6 Addressing: EUI-64, Link-Local, and Static Routes

## لاب 26 — عناوين IPv6: الـ EUI-64 والـ Link-Local والمسارات الثابتة

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 50 – 60 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

في IPv6 العنوان 128 بت، ومحدش بيقعد يكتبه بإيده. فيه طريقتين أساسيتين: إما تحطه انت بالكامل، أو تسيب الراوتر يبنيه من **MAC address** بتاع الواجهة باستخدام **EUI-64**.

واللاب ده بيوضح حاجة كتير من الناس بتغلط فيها: الوصلة ممكن تكون شغالة بـ link-local بس من غير عنوان global، وساعتها المسار الثابت بيتكتب بالـ link-local كـ next-hop.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
   PC1 ── R1 ══ G0/0 ══ G0/0 ══ R2 ── PC2
          G0/1                  G0/1
```

| Device | Interface | Global IPv6 | Link-Local |
|---|---|---|---|
| R1 | G0/1 (LAN-1) | 2001:DB8::230:F2FF:FE36:4502/64 | FE80::230:F2FF:FE36:4502 |
| R1 | G0/0 (WAN) | لا يوجد global | FE80::230:F2FF:FE36:4502 |
| R2 | G0/1 (LAN-2) | 2001:DB8:0:1:201:63FF:FE80:B802/64 | FE80::201:63FF:FE80:B802 |
| R2 | G0/0 (WAN) | لا يوجد global | FE80::201:63FF:FE80:B802 |
| PC1 | Fa0 | 2001:DB8::2/64 | FE80::…:2 |
| PC2 | Fa0 | 2001:DB8:0:1::2/64 | FE80::…:2 |

___
<br>

# How EUI-64 Works

## إزاي الـ EUI-64 بيبني العنوان

```text
Original MAC:  00:30:F2:36:45:02
Split:         00:30:F2  +  36:45:02
Insert FFFE:   00:30:F2:FF:FE:36:45:02
Flip 7th bit:  02:30:F2:FF:FE:36:45:02
IPv6 tail:     230:F2FF:FE36:4502
Full address:  2001:DB8::230:F2FF:FE36:4502
```

<div dir="rtl">

تلات خطوات وبس: اقسم الـ MAC نصين، حط **FFFE** في النص، واقلّب البت السابع. البت السابع ده هو بت الـ **U/L**، وقلبه معناه إن العنوان global مش محلي.

</div>

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — EUI-64 on the LAN interface**

```cisco
R1(config)#interface g0/1
R1(config-if)#ipv6 address 2001:DB8::/64 eui-64
R1(config-if)#ipv6 enable
```

<div dir="rtl">

لاحظ إنك كتبت الـ **prefix** بس، والباقي الراوتر بناه من الـ MAC. لو عايز تحطه يدوي كامل، اكتب العنوان كله من غير `eui-64`.

</div>

**Step 2 — WAN interface with link-local only**

```cisco
R1(config)#interface g0/0
R1(config-if)#ipv6 enable
```

```cisco
R2(config)#interface g0/0
R2(config-if)#ipv6 enable
```

**Step 3 — Look at the result**

```cisco
R1#show ipv6 interface brief
```

```text
GigabitEthernet0/0 [up/up]
    FE80::230:F2FF:FE36:4502 (link-local only, no global address)
    unassigned
GigabitEthernet0/1 [up/up]
    FE80::230:F2FF:FE36:4502 (link-local)
    2001:DB8::230:F2FF:FE36:4502 (global)
```

**Step 4 — Prove the route is missing**

```text
PC1>ping 2001:DB8:0:1::2
Packets: Sent = 4, Received = 0, Lost = 4 (100% loss)
```

```cisco
R1#show ipv6 route
```

```text
C    2001:DB8::/64 is directly connected, GigabitEthernet0/1
```

<div dir="rtl">

الـ R1 عارف شبكته بس. شبكة R2 مش موجودة، فالباقة بتضيع.

</div>

**Step 5 — Add the static route**

```cisco
! عبر link-local كـ next-hop
R1(config)#ipv6 route 2001:DB8:0:1::/64 FE80::201:63FF:FE80:B802

! وعكسها على R2
R2(config)#ipv6 route 2001:DB8::/64 FE80::230:F2FF:FE36:4502
```

<div dir="rtl">

مهم جدًا: لما تستخدم link-local كـ next-hop، لازم تحدد الواجهة الخارجة كمان في بعض الأجهزة. الـ link-local مش فريد على مستوى الشبكة، فهو فريد على الوصلة بس.

</div>

**Step 6 — Verify**

```cisco
R1#show ipv6 route
```

```text
C    2001:DB8::/64 is directly connected, GigabitEthernet0/1
S    2001:DB8:0:1::/64 [1/0] via FE80::201:63FF:FE80:B802
```

```text
PC1>ping 2001:DB8:0:1:201:63FF:FE80:B802
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| EUI-64 | بناء العنوان من الـ MAC |
| FFFE | الجزء اللي بيتحط في نص الـ MAC |
| U/L Bit | البت السابع اللي بيتقلب |
| Link-Local | عنوان محلي على الوصلة، FE80::/10 |
| Next-Hop | الخطوة التالية للباقة |
| Administrative Distance | ثقة المسار |

___
<br>

# Quick Review

## مراجعة سريعة

**What are the three steps of EUI-64?**
اقسم الـ MAC، حط FFFE في النص، اقلب البت السابع.

**Why is the 7th bit flipped?**
عشان يعلّم العنوان إنه global (universal) مش محلي.

**Can a link work with link-local only?**
أيوه، الوصلة شغالة والجيران بيتكلموا، بس مفيش عنوان global.

**Which next-hop do you use when the neighbor has no global address?**
الـ link-local بتاعه.

**How do you check only the static IPv6 routes?**
`show ipv6 route static`.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تنسى تقلب البت السابع.** العنوان بيطلع محلي ومش بيتوجه.

**2. تستخدم link-local كـ next-hop من غير واجهة خارجة.** بعض الأجهزة بترفض الأمر.

**3. تفتكر إن /64 اختياري.** في IPv6 الـ /64 هو المعيار لشبكة محلية.

**4. تكتب `::` أكتر من مرة.** مسموح مرة واحدة بس في العنوان.

**5. تدور على مشكلة routing وهي في الواجهة اللي مفيهاش global address.**

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **Let the MAC build the address, then point the route at the link-local.**
>
> **سيب الـ MAC يبني العنوان، ووجه المسار على الـ link-local.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

عنوان IPv6 طويل، 128 بت، ومحدش هيقعد يكتبه ويحفظه. عشان كده فيه فكرة الـ EUI-64: خد الـ MAC address بتاع الواجهة وابني منه نص العنوان.

الطريقة سهلة: الـ MAC 48 بت، اقسمه نصين 24 و24، وحط في النص FFFE. بقى عندك 64 بت. بس كده العنوان هيبقى محلي، عشان كده بنقلب البت السابع عشان نقوله ده عنوان عام.

طيب لو الوصلة بين الراوترين مش عايزين عليها عناوين عامة؟ عادي جدًا، `ipv6 enable` لوحده بيعمل link-local وخلاص. الراوترين بيتكلموا بيه عادي.

هنا بقى الجزء اللي بيوقف الناس: المسار الثابت. انت بتقول "روح للشبكة دي عن طريق الجار ده"، والجار مش عنده عنوان عام، فعندك عنوانه المحلي بس. تكتبه كـ next-hop وخلاص.

وفي الآخر تختبر بـ ping، وتشوف `show ipv6 route` وتلاقي حرف **S** جنب المسار، يعني static.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
