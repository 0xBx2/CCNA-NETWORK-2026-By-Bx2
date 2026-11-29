<img src="../Assets/Lab16-STP-Configuration-By-Bx2.png">

# Lab 16 — Configuring Spanning Tree

## لاب 16 — إعداد الـ Spanning Tree

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 45 – 55 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

في اللاب اللي فات شفت مين بيكسب الانتخابات. اللاب ده إنت اللي بتقرر: تحدد الجذر بنفسك، وتغير تكلفة مسار، وتظبط أولوية منفذ، وتحمي منافذ الأجهزة الطرفية من أي سويتش غريب يتوصل.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
      SW1 ═══════ SW2
       ║           ║
      SW3 ═══════ SW4
```

<div dir="rtl">

أربع سويتشات في حلقة. الهدف إن كل VLAN يكون ليها جذر مختلف، وده اسمه **Load Balancing** بالـ STP.

</div>

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Choose the roots by hand**

```cisco
! On SW1
spanning-tree vlan 1 root primary
spanning-tree vlan 2 root secondary

! On SW2
spanning-tree vlan 2 root primary
spanning-tree vlan 1 root secondary
```

<div dir="rtl">

الـ `root primary` مش بيحط رقم ثابت، هو بيحسب رقم أقل من الجذر الحالي. والـ `root secondary` بيحط رقم احتياطي أقل من الافتراضي وأعلى من الأساسي.

النتيجة: VLAN 1 جذرها SW1، و VLAN 2 جذرها SW2، فالترافيك بيتوزع على الوصلتين بدل ما وصلة تشيل كل حاجة.

</div>

**Step 2 — Change path cost**

```cisco
interface FastEthernet0/2
spanning-tree vlan 1 cost 100
```

<div dir="rtl">

رفع التكلفة على منفذ بيخلي الـ STP يتجنبه ويدور على طريق تاني. ده مفيد لما تكون عايز تفضّل وصلة معينة.

</div>

**Step 3 — Change port priority**

```cisco
interface FastEthernet0/1
spanning-tree vlan 1 port-priority 240
```

<div dir="rtl">

أولوية المنفذ بتستخدم لما يكون فيه أكتر من طريق بنفس التكلفة. الأقل أولوية بيكسب. القيم بتكون من مضاعفات 16.

</div>

**Step 4 — Protect edge ports**

```cisco
interface FastEthernet0/3
switchport mode access
spanning-tree portfast
spanning-tree bpduguard enable
```

<div dir="rtl">

**PortFast** بيخلي المنفذ يفتح على طول بدل ما يعدي مراحل STP، وده مناسب لمنفذ فيه جهاز مستخدم.

**BPDU Guard** بيقفل المنفذ لو وصل عليه **BPDU**، يعني لو حد وصّل سويتش مكان الجهاز. الاتنين مع بعض بيدوا سرعة وأمان.

</div>

**Step 5 — Verify**

```cisco
show spanning-tree active
show spanning-tree interface fastEthernet 0/2
show running-config interface fastEthernet 0/3
```

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| root primary | يخلي السويتش جذر للـ VLAN |
| root secondary | جذر احتياطي |
| Path Cost | تكلفة الطريق |
| Port Priority | أولوية المنفذ عند تساوي التكلفة |
| PortFast | فتح المنفذ فورًا للأجهزة الطرفية |
| BPDU Guard | قفل المنفذ لو وصل عليه BPDU |
| Load Balancing | توزيع الترافيك على أكتر من وصلة |

___
<br>

# Quick Review

## مراجعة سريعة

**What does root primary do?**
بيخلي السويتش جذر للـ VLAN برقم أولوية أقل من الجذر الحالي.

**When do you change path cost?**
لما تحب تفضّل طريق أو تتجنب وصلة معينة.

**Why put portfast on an access port?**
عشان الجهاز يشتغل فورًا من غير انتظار مراحل STP.

**What does BPDU Guard do?**
بيقفل المنفذ لو استقبل **BPDU**، يعني حد وصّل سويتش مكان الجهاز.

**Why give VLAN 1 and VLAN 2 different roots?**
لتوزيع الترافيك على أكتر من وصلة بدل ما وصلة واحدة تشيل كل حاجة.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تحط portfast على منفذ بين سويتشين.** ممكن يعمل حلقة، والـ STP مش هيلحق يمنعها.

**2. تنسى bpduguard.** portfast لوحده من غير حماية باب مفتوح.

**3. تفتكر root primary بيحط رقم ثابت.** هو بيحسبه، ولو حابب رقم محدد استخدم `spanning-tree vlan 1 priority 4096`.

**4. تنسى إن التغيير بيأثر على VLAN واحدة بس.** كل أمر لازم تحدد معاه الـ VLAN.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **You can choose the root, but never remove the loop protection.**
>
> **إنت اللي تختار الجذر، لكن متشيلش حماية الحلقة أبدًا.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

الـ STP بيختار الجذر لوحده، لكن ساعات الاختيار ده مش أحسن حاجة. ممكن يختار سويتش قديم وضعيف، وكل الترافيك يعدي عليه.

عشان كده إنت بتتدخل: `root primary` بيقول للسويتش "خليك إنت الجذر"، و`root secondary` بيقول "خليك الاحتياطي". والحلو إنك تقدر تعمل كده لكل VLAN لوحده، فـ VLAN 1 جذرها سويتش، وVLAN 2 جذرها سويتش تاني، والترافيك بيتوزع.

بعد كده فيه أدوات دقيقة: تكلفة المنفذ، وأولوية المنفذ. الأولانية بتغير رأي الـ STP في الطريق، والتانية بتحسم لما يكون فيه طريقين بنفس التكلفة.

وآخر حاجة وهي الأهم في الشغل الحقيقي: منافذ الأجهزة. المستخدم بيوصل لابتوبه، وبعد ما يشيله ويرجع، محتاج يشتغل على طول مش يستنى دقيقة. دي وظيفة **PortFast**. لكن PortFast لوحده خطر، لأن لو حد وصّل سويتش مكان اللابتوب، ممكن يعمل حلقة. عشان كده بنحط **BPDU Guard** معاه، بيقفل المنفذ أول ما يشوف BPDU.

القاعدة: السرعة والأمان مش أعداء، خد الاتنين مع بعض.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
