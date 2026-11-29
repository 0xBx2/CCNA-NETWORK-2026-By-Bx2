<img src="../Assets/Lab11-VLANs-Part-1-By-Bx2.png">

# Lab 11 — VLANs Part 1: Configuration and Inter-VLAN Routing

## لاب 11 — الـ VLANs الجزء الأول: الإعداد والتوجيه بينها

> **Level:** Beginner · **Tool:** Cisco Packet Tracer · **Time:** 45 – 60 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

السويتش بيوزع الترافيك على كل الأجهزة في نفس الشبكة. لكن في شركة حقيقية، قسم الهندسة مش المفروض يشوف ترافيك قسم الموارد البشرية. الحل هو الـ **VLAN**: تقسيم السويتش الواحد لشبكات منطقية منفصلة.

في اللاب ده هتعمل تلات **VLAN** على سويتش واحد، وتوصل بينهم براوتر.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
PC1 ─┐ VLAN 10
PC2 ─┤
PC3 ─┤ VLAN 20
PC4 ─┼── SW1 ── R1 (3 interfaces)
PC5 ─┤ VLAN 30
PC6 ─┘
```

___
<br>

# VLAN Plan

## خطة الـ VLANs

| VLAN | Name | Subnet | Gateway | Hosts |
|---|---|---|---|---|
| 10 | Engineering | 10.0.0.0/26 | 10.0.0.62 | PC1, PC2 |
| 20 | HR | 10.0.0.64/26 | 10.0.0.126 | PC3, PC4 |
| 30 | Sales | 10.0.0.128/26 | 10.0.0.190 | PC5, PC6 |

<div dir="rtl">

كل **VLAN** شبكة مستقلة، وعنوان البوابة هو آخر عنوان قابل للاستخدام في البلوك.

</div>

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — PC addresses**

<div dir="rtl">

كل جهاز بياخد عنوان من شبكة الـ VLAN بتاعه، والـ Gateway هو عنوان الراوتر في نفس الـ VLAN.

</div>

**Step 2 — Router interfaces**

```cisco
interface gigabitEthernet 0/0
ip address 10.0.0.62 255.255.255.192
no shutdown
```

```cisco
interface gigabitEthernet 0/1
ip address 10.0.0.126 255.255.255.192
no shutdown
```

```cisco
interface gigabitEthernet 0/2
ip address 10.0.0.190 255.255.255.192
no shutdown
```

**Step 3 — Create the VLANs**

```cisco
vlan 10
name Engineering

vlan 20
name HR

vlan 30
name Sales
```

**Step 4 — Assign ports**

```cisco
interface gigabitEthernet 0/1
switchport mode access
switchport access vlan 10
```

<div dir="rtl">

كل منفذ بيتمسك بـ VLAN معينة. المنفذ اللي في وضع **access** بيشيل ترافيك VLAN واحدة بس.

</div>

**Step 5 — Verify**

```cisco
show vlan brief
show ip interface brief
```

```text
PC1> ping 10.0.0.4
```

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| VLAN | شبكة منطقية داخل السويتش |
| Access Port | منفذ بيخدم VLAN واحدة |
| Trunk Port | منفذ بيشيل أكتر من VLAN |
| Broadcast Domain | نطاق البث، كل VLAN نطاق لوحده |
| show vlan brief | أمر بيعرض الـ VLANs والمنافذ |

___
<br>

# Quick Review

## مراجعة سريعة

**What does a VLAN do?**
بيقسم السويتش الواحد لشبكات منطقية منفصلة، كل واحدة نطاق بث لوحدها.

**Which command puts a port in a VLAN?**
`switchport access vlan 10`

**Why is a router needed between VLANs?**
لأن كل VLAN شبكة مستقلة، والترافيك بين الشبكات محتاج جهاز طبقة تالتة.

**What does show vlan brief show?**
الـ VLANs الموجودة والمنافذ المخصصة لكل واحدة.

**Do two PCs in different VLANs talk without a router?**
لا، حتى لو على نفس السويتش.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تنسى تعمل VLAN قبل ما تخصص المنفذ.** المنفذ بيتمسك برقم مش موجود.

**2. تحط البوابة غلط.** كل VLAN ليها بوابة من شبكتها، مش بوابة واحدة للكل.

**3. تفتكر إن المنفذين على نفس السويتش هيتكلموا.** لو في VLANs مختلفة، محتاج راوتر.

**4. تنسى إن الـ VLANs أمان مش تنظيم بس.** الفصل ده بيمنع قسم يشوف ترافيك قسم تاني.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **One switch, many networks.**
>
> **سويتش واحد، شبكات كتير.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

تخيل شركة عندها سويتش واحد كبير، وكل الموظفين متوصلين بيه. قسم الحسابات وقسم الهندسة وقسم المبيعات كلهم على نفس السويتش. المشكلة إن أي رسالة بث بتوصل للكل، وأي حد يقدر يشوف ترافيك التاني.

الـ VLAN حل بسيط: بنقسم السويتش لشبكات منطقية. كل قسم في VLAN. المنافذ بتتوزع على الـ VLANs، والنتيجة إن كل VLAN بقت شبكة لوحدها.

بس فيه مشكلة: دلوقتي قسم الهندسة مش عارف يوصل لقسم المبيعات. وده طبيعي، لأنهم بقوا شبكتين مختلفتين، والترافيك بين شبكات محتاج راوتر.

عشان كده الراوتر في اللاب ده عنده تلات منافذ، كل منفذ في VLAN. كل منفذ عنده عنوان، وده العنوان هو الـ Gateway لأجهزة الـ VLAN دي.

حاجة مهمة: كل VLAN ليها شبكتها وقناعها. في اللاب ده استخدمنا /26، يعني كل VLAN بتشيل 62 جهاز. عشان كده العناوين 10.0.0.0 و10.0.0.64 و10.0.0.128.

الفكرة اللي تخرج بيها: الـ VLAN مش رفاهية تنظيمية، هو أساس الأمان والتحكم. وأول ما تفصل، تفتكر إنك محتاج راوتر يربط بين الأجزاء.

</div>

___
<br>

<div dir="rtl">

**المصدر:** اللاب ده متبني على Day 16 من ريبو https://github.com/TushanDorsey/Network-Engineering-Labs-CCNA-2026 ، واتعادت صياغته وشرحه بالعربي.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
