<img src="../Assets/Lab12-VLANs-Part-2-By-Bx2.png">

# Lab 12 — VLANs Part 2: Trunks, Allowed Lists, and Router-on-a-Stick

## لاب 12 — الـ VLANs الجزء التاني: الترنك والقوائم المسموحة والراوتر على عصا

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 50 – 60 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

في اللاب اللي فات كل VLAN كانت على سويتش واحد. لما يبقى عندك سويتشين، إزاي VLAN 10 تبقى موجودة في الاتنين؟ مش بتحط كابل لكل VLAN، بتحط كابل واحد بيشيلهم كلهم، وده اسمه **Trunk**.

واللاب ده بيكمل: إزاي تحدد أنهي VLANs مسموح لها تعدي على الترنك، وإيه مشكلة **Native VLAN**، وإزاي راوتر واحد بمنفذ واحد يخدم كل الـ VLANs.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
PC1 ─┐                    ┌─ PC4
PC2 ─┼── SW1 ══trunk══ SW2 ─┼─ PC5
PC3 ─┘        │            └─ PC6
              │
           R1 (ROAS)
```

<div dir="rtl">

الخط المزدوج هو الترنك. الـ **ROAS** معناه **Router on a Stick**: راوتر واحد بمنفذ واحد، جواه منافذ فرعية (**Subinterfaces**) لكل VLAN.

</div>

___
<br>

# Trunk Basics

## أساسيات الترنك

```cisco
interface gigabitEthernet 0/1
switchport mode trunk
```

<div dir="rtl">

الترنك بيوسم كل إطار برقم الـ VLAN بتاعه، وده اسمه **802.1Q Tagging**. عشان كده السويتش التاني بيعرف الإطار ده بتاع أنهي VLAN.

</div>

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Baseline**

```cisco
show interfaces trunk
```

<div dir="rtl">

شوف الوضع الحالي: الترنك شغال؟ أنهي VLANs مسموحة؟ الـ Native VLAN رقم كام؟

</div>

**Step 2 — Limit the allowed VLANs**

```cisco
interface gigabitEthernet 0/1
switchport trunk allowed vlan 10,20
```

<div dir="rtl">

بكده VLAN 30 مش هتعدي على الترنك ده، وأجهزتها مش هتوصل للسويتش التاني. لو عايز تضيف VLAN بدون ما تمسح الباقي:

</div>

```cisco
switchport trunk allowed vlan add 30
```

<div dir="rtl">

الفرق بين `allowed vlan 10,20` و `allowed vlan add 30` مهم: الأول بيعيد كتابة القائمة، التاني بيضيف عليها.

</div>

**Step 3 — Native VLAN**

```cisco
switchport trunk native vlan 99
```

<div dir="rtl">

الـ **Native VLAN** هي الـ VLAN اللي بتمشي على الترنك من غير وسم. لازم تكون نفس الرقم على الطرفين. لو مختلفين، السويتش بيطلع تحذير، والترافيك بيتسرب بين VLANs مختلفة، وده مشكلة أمان مش مشكلة أداء بس.

</div>

**Step 4 — Router on a Stick**

```cisco
interface gigabitEthernet 0/0
no shutdown

interface gigabitEthernet 0/0.10
encapsulation dot1Q 10
ip address 10.0.0.62 255.255.255.192

interface gigabitEthernet 0/0.20
encapsulation dot1Q 20
ip address 10.0.0.126 255.255.255.192
```

<div dir="rtl">

كل منفذ فرعي بيقول للراوتر: "أنا VLAN رقم كذا"، وبياخد عنوان البوابة بتاعها. المنفذ الأم لازم يكون مفتوح، لكنه مش بياخد عنوان.

</div>

**Step 5 — Verify**

```cisco
show interfaces trunk
show vlan brief
show ip interface brief
```

```text
PC1> ping 10.0.0.130
```

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| Trunk | منفذ بيشيل أكتر من VLAN |
| 802.1Q | معيار الوسم على الترنك |
| Native VLAN | VLAN بتمشي بدون وسم |
| ROAS | راوتر بمنافذ فرعية لكل VLAN |
| Subinterface | منفذ فرعي جوه منفذ فيزيائي |
| Allowed VLAN List | قائمة الـ VLANs المسموح لها بالمرور |

___
<br>

# Quick Review

## مراجعة سريعة

**What is a trunk port?**
منفذ بيشيل ترافيك أكتر من VLAN في نفس الوقت.

**How does the receiving switch know the VLAN of a frame?**
من الوسم **802.1Q** اللي على الإطار.

**What happens with a native VLAN mismatch?**
تحذير على السويتش، واحتمال تسريب ترافيك بين VLANs.

**What does encapsulation dot1Q 10 do?**
بيربط المنفذ الفرعي بـ VLAN رقم 10.

**Difference between allowed vlan 10 and allowed vlan add 10?**
الأول بيكتب القائمة من الأول، التاني بيضيف على الموجود.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تستخدم allowed vlan وتنسى add.** فتمسح كل الـ VLANs اللي كانت مسموحة.

**2. تنسى native VLAN على طرف واحد.** تحذير وإمكانية تسريب.

**3. تنسى no shutdown على المنفذ الأم في ROAS.** المنافذ الفرعية مش هتشتغل.

**4. تنسى إن ROAS محتاج السويتش منفذ ترنك.** لو المنفذ access، الراوتر مش هيشوف غير VLAN واحدة.

**5. تحط عنوان IP على المنفذ الأم والمنافذ الفرعية.** المنفذ الأم بيبقى بدون عنوان.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **One cable, many VLANs, one tag each.**
>
> **كابل واحد، VLANs كتير، ووسم لكل إطار.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

تخيل عندك سويتشين في دورين مختلفين، وعايز VLAN 10 و20 و30 تبقى موجودة في الاتنين. الحل الساذج إنك تحط كابل لكل VLAN. تخيل بقى عندك 20 VLAN.

الترنك حل ده: كابل واحد بيشيل كل الـ VLANs، وكل إطار بيمشي عليه بيكون معلّم عليه رقم الـ VLAN بتاعه. السويتش التاني بيقرأ العلامة ويعرف الإطار ده رايح فين.

بعد كده تبدأ تسأل: هل كل الـ VLANs لازم تعدي على الكابل ده؟ لأ. تقدر تحدد قائمة مسموحة، والباقي بيتوقف عند الحد. ده مفيد للأمان وللأداء.

وفيه حاجة اسمها Native VLAN، وهي VLAN بتمشي على الترنك من غير علامة. لازم تكون نفس الرقم على الطرفين. لو مختلفة، السويتش بيحذرك، وفيه احتمال إن ترافيك VLAN يتسرب لـ VLAN تانية.

آخر جزء: الراوتر على عصا. راوتر واحد، منفذ واحد، لكن جواه منافذ فرعية. كل منفذ فرعي بيقول "أنا VLAN 10" وبياخد عنوان البوابة بتاعها. بالطريقة دي راوتر واحد بيخدم كل الـ VLANs بكابل واحد.

</div>

___
<br>

<div dir="rtl">

**المصدر:** اللاب ده متبني على Day 17 من ريبو https://github.com/TushanDorsey/Network-Engineering-Labs-CCNA-2026 ، واتعادت صياغته وشرحه بالعربي.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
