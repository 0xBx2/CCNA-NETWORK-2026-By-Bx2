<img src="../Assets/Lab18-EtherChannel-By-Bx2.png">

# Lab 18 — EtherChannel: LACP, PAgP, Static, and Load Balancing

## لاب 18 — الـ EtherChannel: LACP و PAgP والربط الثابت وتوزيع الحمل

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 50 – 60 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

لو عندك كابلين بين سويتشين، الـ **STP** هيقفل واحد منهم عشان يمنع الحلقة. يعني الكابل التاني قاعد كاحتياطي ومش شغال.

الـ **EtherChannel** بيحل المشكلة دي: بيجمع الكابلات في قناة واحدة منطقية. الـ STP بيشوفها وصلة واحدة، فمش بيقفل حاجة، والسرعة بتتجمع.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
ASW1 ══(2 links)══ DSW1
ASW2 ══(2 links)══ DSW2
DSW1 ──(routed)── DSW2

PC1, PC2 ── 172.16.1.0/24
SRV1     ── 172.16.2.0/24
```

| Device | Model | Role |
|---|---|---|
| ASW1, ASW2 | 2960 | سويتشات وصول |
| DSW1, DSW2 | 3650 | سويتشات توزيع |

___
<br>

# Three Ways To Bundle

## تلات طرق للربط

| Mode | Protocol | ملاحظة |
|---|---|---|
| **active** | LACP | بيبدأ التفاوض |
| **passive** | LACP | بيرد بس، مش بيبدأ |
| **desirable** | PAgP | بروتوكول Cisco، بيبدأ التفاوض |
| **auto** | PAgP | بيرد بس |
| **on** | بدون بروتوكول | ربط ثابت، لازم على الطرفين |

<div dir="rtl">

قاعدة سريعة: **active** مع **active** أو **passive** بيشتغل. **desirable** مع **desirable** أو **auto** بيشتغل. **on** لازم يكون على الطرفين، لأن مفيش تفاوض.

</div>

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — LACP bundle (access side)**

```cisco
interface range GigabitEthernet1/0/3 - 4
channel-group 1 mode active
spanning-tree portfast trunk
no shutdown

interface Port-channel1
switchport trunk encapsulation dot1q
switchport mode trunk
```

**Step 2 — LACP bundle (distribution side)**

```cisco
interface range GigabitEthernet1/0/3 - 4
channel-group 1 mode active
no shutdown

interface Port-channel1
switchport trunk encapsulation dot1q
switchport mode trunk
```

<div dir="rtl">

لاحظ إن الإعدادات بتتكرر على الـ **Port-channel** نفسه، مش على المنافذ الفردية. المنافذ بتتعامل كأنها أعضاء، والقناة هي اللي بتاخد إعدادات الـ VLAN والترنك.

</div>

**Step 3 — PAgP bundle**

```cisco
interface range GigabitEthernet1/0/3 - 4
channel-group 1 mode desirable
```

**Step 4 — Static bundle on a routed link**

```cisco
interface range GigabitEthernet1/0/1 - 2
channel-group 12 mode on
no switchport
ip address 10.0.0.1 255.255.255.252

interface Port-channel12
no switchport
ip address 10.0.0.1 255.255.255.252
```

**Step 5 — A real error worth knowing**

```text
%EC-5-CANNOT_BUNDLE2: Gig0/1 is not compatible with Gig0/2
and will be suspended (dtp mode of Gig0/1 is on, Gig0/2 is off)
```

<div dir="rtl">

الرسالة دي معناها إن المنفذين مش متطابقين في الإعدادات، فالسويتش رفض يضمهم. **كل المنافذ في القناة لازم تكون متطابقة**: نفس السرعة، نفس الاتجاه، نفس وضع الـ VLAN، نفس وضع DTP.

</div>

**Step 6 — Verify**

```cisco
show etherchannel summary
show interfaces port-channel 1
show interfaces trunk
```

<div dir="rtl">

في `show etherchannel summary` عايز تشوف حرف **SU**، يعني القناة شغالة ومستخدمة.

</div>

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| EtherChannel | تجميع كابلات في قناة واحدة |
| LACP | بروتوكول معياري للتفاوض |
| PAgP | بروتوكول Cisco للتفاوض |
| Port-channel | الواجهة المنطقية للقناة |
| Load Balancing | توزيع الترافيك على الكابلات |
| Suspended Port | منفذ مرفوض من القناة |

___
<br>

# Quick Review

## مراجعة سريعة

**Why use EtherChannel?**
لتجميع سرعة أكتر من كابل، ومنع STP من قفل الكابلات الزيادة.

**Which two modes form an LACP bundle?**
**active** مع **active** أو **passive**.

**What happens if the member ports are configured differently?**
القناة بترفض المنفذ المخالف، وبيظهر خطأ **CANNOT_BUNDLE2**.

**What does SU mean in show etherchannel summary?**
القناة في وضع **Switch** وشغالة **Up**.

**Does EtherChannel multiply the speed of a single flow?**
لأ. التوزيع بيحصل لكل تدفق على حدة، فتدفق واحد بيمشي على كابل واحد.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تختار auto مع auto.** مش هيتفقوا، لأن مفيش حد بيبدأ التفاوض.

**2. تنسى تطابق الإعدادات.** سرعة أو وضع VLAN مختلف بيمنع الضم.

**3. تحط on على طرف وتفاوض على التاني.** مش هيشتغل.

**4. تفتكر إن EtherChannel بيخلي التدفق الواحد أسرع.** التوزيع على مستوى التدفقات، مش على مستوى الباكيت.

**5. تنسى إن الـ Port-channel هو اللي بياخد إعدادات الـ trunk.** المنافذ الأعضاء بتورث.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **Many cables, one logical link.**
>
> **كابلات كتير، وصلة منطقية واحدة.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

تخيل عندك سويتشين بينهم كابلين، وعايز سرعة أكتر. تركب الكابل التاني، وتلاقي الـ STP قافله، لأن الكابلين بيعملوا حلقة. يعني الكابل التاني قاعد بياخد تراب.

الـ EtherChannel بيحل ده بفكرة بسيطة: خد الكابلين، واعمل منهم قناة واحدة. الـ STP بيشوفها وصلة واحدة، فمش بيقفل حاجة، والاتنين بيشتغلوا مع بعض.

فيه تلات طرق: LACP وده معياري، و PAgP وده بتاع Cisco، وربط ثابت اسمه on. أهم حاجة تعرفها: أنهي أوضاع بتتفق مع أنهي. active مع active أو passive، desirable مع desirable أو auto، و on لازم على الطرفين.

وأشهر خطأ هتشوفه في الشغل: `CANNOT_BUNDLE2`. معناها إن فيه منفذ مش زي أخواته، فالسويتش رفض يضمه. الحل إنك تقارن الإعدادات منفذ بمنفذ: السرعة، الاتجاه، وضع الـ VLAN، ووضع DTP.

وآخر نقطة بتخبط الناس: EtherChannel مش بيخلي تحميل ملف واحد أسرع. هو بيوزع التدفقات المختلفة على الكابلات. ملف واحد بيمشي على كابل واحد.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
