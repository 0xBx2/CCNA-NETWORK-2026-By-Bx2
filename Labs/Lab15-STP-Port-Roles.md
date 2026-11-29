<img src="../Assets/Lab15-STP-Port-Roles-By-Bx2.png">

# Lab 15 — Analyzing STP: Port Roles Across Four Switches

## لاب 15 — تحليل STP: أدوار المنافذ على أربع سويتشات

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 40 – 50 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

لو وصلت سويتشات ببعض في حلقة، الترافيك هيلف للأبد. الـ **STP** بيمنع ده، لكنه بيعملها بطريقة لازم تفهمها: بينتخب سويتش رئيسي، وبعدها يقفل المنافذ اللي بتعمل حلقة.

اللاب ده مش إعداد، هو قراءة. هتبص على الشبكة وتحدد مين الرئيسي، وليه، وكل منفذ دوره إيه.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
        SW3 (Root Bridge)
       /    |    \
     SW1   SW2   SW4
       \    |    /
        (redundant links)
```

___
<br>

# Who Wins The Election

## مين بيكسب الانتخابات

<div dir="rtl">

اختيار الـ **Root Bridge** بيتم بخطوتين:

**1. أقل Priority** يفوز.

**2. لو التساوي، أقل MAC Address** يفوز.

الـ Priority الافتراضي 32768، وبيتضاف عليه رقم الـ VLAN. عشان كده هتلاقي أرقام زي 32769.

</div>

| Switch | Priority | MAC | Role |
|---|---|---|---|
| SW3 | 24577 | 00E0.F9E6.44A5 | **Root Bridge** |
| SW2 | 28673 | 0002.16D6.D0B8 | Non-root |
| SW1 | 32769 | 0001.4338.79D8 | Non-root |
| SW4 | 32769 | 0090.0C01.9587 | Non-root |

<div dir="rtl">

SW3 كسب لأن رقمه 24577، أقل من الكل. مفيش داعي نبص على الـ MAC هنا.

</div>

___
<br>

# Port Roles

## أدوار المنافذ

| Role | Meaning |
|---|---|
| **Root Port** | أفضل منفذ عند كل سويتش للوصول للجذر، واحد بس لكل سويتش |
| **Designated Port** | المنفذ المسؤول عن الجزء ده من الشبكة، بيفضل شغال |
| **Alternate / Non-Designated** | منفذ احتياطي، بيفضل مقفول لحد ما يحتاجه |

<div dir="rtl">

الـ **Root Bridge** كل منافذه **Designated**. كل سويتش تاني عنده **Root Port** واحد بيفضل شغال، والباقي بيقفل.

</div>

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Find the root bridge**

```cisco
show spanning-tree
```

<div dir="rtl">

في أول سطور هتلاقي **Root ID**، ده عنوان الجذر ورقمه. لو نفس رقم السويتش اللي إنت عليه، يبقى إنت الجذر.

</div>

**Step 2 — Inspect the root**

```cisco
show spanning-tree detail
```

**Step 3 — Inspect a non-root switch**

<div dir="rtl">

هتلاقي **Root Port** محدد، و**Path Cost**، و**Designated Root**. الـ Path Cost هو مجموع تكاليف الطريق للجذر.

</div>

**Step 4 — Inspect each interface**

```cisco
show spanning-tree interface fastEthernet 0/1
```

___
<br>

# The Result

## النتيجة

| Switch | Port | Role | State | Cost |
|---|---|---|---|---|
| SW3 | F0/1 | Designated | Forwarding | 19 |
| SW3 | G0/1 | Designated | Forwarding | 4 |
| SW1 | F0/4 | Root | Forwarding | 19 |
| SW1 | F0/1 | Alternate | Blocking | 19 |
| SW2 | G0/1 | Root | Forwarding | 4 |
| SW2 | F0/3 | Alternate | Blocking | 19 |
| SW4 | G0/2 | Root | Forwarding | 4 |
| SW4 | G0/1 | Designated | Forwarding | 4 |

<div dir="rtl">

لاحظ إن المنافذ المقفولة هي اللي كانت هتعمل الحلقة. مفيش ترافيك عليها، لكنها جاهزة تاخد مكان أي وصلة تقع.

</div>

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| STP | بروتوكول منع الحلقات |
| Root Bridge | السويتش الرئيسي |
| Root Port | أفضل منفذ للوصول للجذر |
| Designated Port | المنفذ الشغال المسؤول |
| Alternate Port | منفذ احتياطي مقفول |
| Path Cost | تكلفة الطريق للجذر |
| Bridge ID | الأولوية + عنوان MAC |

___
<br>

# Quick Review

## مراجعة سريعة

**How is the root bridge chosen?**
بأقل **Priority**، ولو التساوي بأقل **MAC**.

**What is a root port?**
أفضل منفذ عند السويتش للوصول للجذر.

**Why does a port block?**
عشان يمنع الحلقة، ويفضل احتياطي.

**How many root ports does a switch have?**
واحد بس، ما عدا الـ Root Bridge نفسه اللي ملهوش root port.

**What is the default priority?**
32768، وبيتضاف عليه رقم الـ VLAN.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تفتكر إن الأولوية لوحدها بتحسم دايمًا.** لو رقمين متساويين، الـ MAC هو اللي بيحسم.

**2. تنسى إضافة رقم الـ VLAN للـ Priority.** 32768 في VLAN 1 بتبقى 32769.

**3. تحسب إن المنفذ المقفول معطل.** هو شغال، لكنه واقف عشان ميعملش حلقة.

**4. تعتمد على المسار الأقصر عددًا.** الـ STP بيحسب التكلفة، مش عدد الأجهزة.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **One root, one path, one blocked port per loop.**
>
> **جذر واحد، طريق واحد، ومنفذ مقفول لكل حلقة.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

لو وصلت تلات سويتشات في دايرة، وحصل بث، الباكيت هيلف في الدايرة للأبد. الشبكة بتقف. عشان كده الـ STP بيشتغل.

أول حاجة بيعملها: يختار رئيس. مين؟ أقل رقم أولوية، ولو التساوي أقل MAC. في اللاب ده SW3 رقمه 24577، أقل من الكل، فبقى هو الجذر.

بعد كده كل سويتش يختار أفضل طريق للجذر، وده اسمه Root Port. الباقي بيقفل، ويبقى احتياطي.

الفكرة اللي لازم تستوعبها: القفل مش عيب. القفل ده هو اللي بيحمي الشبكة من الحلقة. ولما وصلة تقع، المنفذ المقفول بيفتح وياخد مكانها.

ولو حبيت تتحكم في الاختيار بإيدك، تقدر تحدد مين يكون الجذر بأمر `root primary`، وتحدد مين الاحتياطي بـ `root secondary`. ده اللاب الجاي.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
