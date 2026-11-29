<img src="../Assets/Lab13-Multilayer-Switching-By-Bx2.png">

# Lab 13 — Multilayer Switching: SVIs and Inter-VLAN Routing

## لاب 13 — السويتش متعدد الطبقات: الـ SVI والتوجيه بين الـ VLANs

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 50 – 60 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

في اللاب اللي فات التوجيه بين الـ VLANs كان براوتر خارجي بمنافذ فرعية. اللاب ده بيستبدله بحل أفضل: سويتش طبقة تالتة بيوجّه بنفسه، من غير راوتر إضافي.

الحل ده اسمه **Multilayer Switching**، وأداته الأساسية هي **SVI**، يعني واجهة VLAN.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
PC1..PC7 ── SW1 ── SW2 (3650 multilayer) ── R1 ── Internet
```

| Device | Model | Role |
|---|---|---|
| R1 | 2911 | راوتر الحدود ناحية الإنترنت |
| SW1 | 2960 | سويتش وصول |
| SW2 | 3650 | سويتش متعدد الطبقات، هو اللي بيوجّه |
| PC1-PC7 | PC | أجهزة في VLAN 10 و20 و30 |

___
<br>

# Addressing Plan

## خطة العناوين

| VLAN | Subnet | Gateway |
|---|---|---|
| VLAN 10 | 10.0.0.0/26 | 10.0.0.62 |
| VLAN 20 | 10.0.0.64/26 | 10.0.0.126 |
| VLAN 30 | 10.0.0.128/26 | 10.0.0.190 |
| Transit link | 10.0.0.192/30 | R1 = 10.0.0.194، SW2 = 10.0.0.193 |

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Turn the link to R1 into a routed link**

```cisco
R1(config)# interface g0/0
R1(config-if)# ip address 10.0.0.194 255.255.255.252
```

```cisco
SW2(config)# interface g1/0/2
SW2(config-if)# no switchport
SW2(config-if)# ip address 10.0.0.193 255.255.255.252
SW2(config-if)# no shutdown
```

<div dir="rtl">

الـ `no switchport` بيحول المنفذ من منفذ سويتش لمنفذ راوتر، وده اللي بيسمح له ياخد عنوان **IP** ويكون نقطة توجيه.

</div>

**Step 2 — Default route on the switch**

```cisco
SW2(config)# ip route 0.0.0.0 0.0.0.0 10.0.0.194
```

```text
SW2# show ip route
C    10.0.0.192/30 is directly connected, GigabitEthernet1/0/2
S*   0.0.0.0/0 [1/0] via 10.0.0.194
```

**Step 3 — SVIs as gateways**

```cisco
SW2(config)# interface vlan 10
SW2(config-if)# ip address 10.0.0.62 255.255.255.192
SW2(config-if)# no shutdown
```

<div dir="rtl">

نفس الشيء لـ VLAN 20 و VLAN 30. الـ **SVI** هو واجهة منطقية للـ VLAN كلها، وهو اللي بيبقى الـ Gateway للأجهزة.

</div>

**Step 4 — Test inter-VLAN**

```text
PC1> ping 10.0.0.4
```

**Step 5 — Test internet access**

```text
PC1> ping 1.1.1.1
```

<div dir="rtl">

أول رد ممكن يتأخر أو يفشل مرة، وبعدها يشتغل. ده طبيعي بسبب **ARP** أول مرة.

</div>

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| Multilayer Switch | سويتش بيشتغل في الطبقة التانية والتالتة |
| SVI | واجهة منطقية بتمثل VLAN كاملة |
| no switchport | تحويل منفذ لمنفذ توجيه |
| Routed Port | منفذ بياخد عنوان IP وبيوجه |
| Default Route | مسار لكل الشبكات 0.0.0.0/0 |
| Transit Link | وصلة صغيرة بين جهازين توجيه |

___
<br>

# Quick Review

## مراجعة سريعة

**What is an SVI?**
واجهة منطقية بتمثل VLAN كاملة، وبتستخدم كبوابة لأجهزتها.

**Why use a multilayer switch instead of ROAS?**
لأن التوجيه بيحصل جوه السويتش، فأسرع ومش محتاج راوتر خارجي ولا كابل إضافي.

**What does no switchport do?**
بيحول المنفذ لمنفذ توجيه يقدر ياخد عنوان IP.

**Why is the link between SW2 and R1 a /30?**
لأنه وصلة بين جهازين بس، فمش محتاج أكتر من عنوانين.

**Why a default route on SW2?**
عشان أي ترافيك لشبكة غير معروفة يمشي ناحية R1 اللي رايح للإنترنت.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تحاول تحط IP على منفذ سويتش.** لازم `no switchport` الأول.

**2. تنسى تعمل SVI.** الأجهزة مش هتلاقي بوابة.

**3. تنسى المسار الافتراضي.** التوجيه بين VLANs شغال والإنترنت لأ.

**4. تنسى إن الـ SVI محتاج VLAN موجودة.** لو الـ VLAN مش متعملة، الواجهة مش هتشتغل.

**5. تحط الـ Gateway على أجهزة VLAN غلط.** كل VLAN ليها SVI خاص بها.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **The switch can route now.**
>
> **السويتش بقى يقدر يوجه.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

في اللاب اللي فات، عشان نربط بين الـ VLANs جبنا راوتر وحطينا له منافذ فرعية. شغال، بس فيه مشكلة: كل الترافيك بين الأقسام لازم يطلع من السويتش ويروح للراوتر ويرجع تاني. يعني لفّة على الفاضي.

اللاب ده بيقول: ليه؟ السويتش نفسه لو عنده قدرة التوجيه، يوجّه بنفسه. السويتشات اللي زي 3650 عندها القدرة دي.

إزاي؟ بحاجتين. الأولى: منفذ من منافذه بنحوله من منفذ سويتش لمنفذ راوتر بـ `no switchport`، وبنحط عليه عنوان صغير /30 يوصله بالراوتر اللي رايح للإنترنت.

التانية: بنعمل لكل VLAN واجهة اسمها SVI. الواجهة دي بتمثل الـ VLAN كلها، وبتاخد عنوان البوابة بتاعها. الأجهزة في الـ VLAN بتعتبر العنوان ده هو الـ Gateway.

النتيجة: الجهاز في VLAN 10 بيبعت لجهاز في VLAN 20، والسويتش بيوجّه الباكيت جواه على طول من غير ما يطلع لراوتر خارجي.

بعد كده بنحط مسار افتراضي على السويتش بيقول: أي حاجة مش عارفها، ابعتا للراوتر. والراوتر بيكمل للإنترنت.

الفكرة اللي تخرج بيها: كل ما تقلل الأجهزة اللي الترافيك بيلف عليها، الشبكة بتسرع وبتقل نقاط الفشل.

</div>

___
<br>

<div dir="rtl">

**المصدر:** اللاب ده متبني على Day 18 من ريبو https://github.com/TushanDorsey/Network-Engineering-Labs-CCNA-2026 ، واتعادت صياغته وشرحه بالعربي.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
