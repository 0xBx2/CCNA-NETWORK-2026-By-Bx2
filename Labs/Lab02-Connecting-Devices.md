<img src="../Assets/Lab02-Cable-Types-By-Bx2.png">

# Lab 2 — Connecting Devices & Cable Types

## لاب 2 — توصيل الأجهزة وأنواع الكابلات

> **Level:** Beginner · **Tool:** Cisco Packet Tracer · **Time:** 25 – 40 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

اللاب ده عن الطبقة الأولى في الـ **OSI Model**، يعني **Physical Layer**. الفكرة إن كل نوع كابل له مكان بيستخدم فيه، والاختيار مش مزاج، هو محسوب على حسب نوع الجهازين والمسافة بينهم.

هتبني شبكة فيها موقعين، وتوصل كل جهازين بكابل صح.

</div>

___
<br>

# The Rule You Need First

## القاعدة اللي محتاجها الأول

<div dir="rtl">

قبل أي حاجة، فيه قاعدة واحدة بتحل 90% من أسئلة الكابلات:

**جهازين مختلفين في النوع → Straight-Through**

**جهازين من نفس النوع → Crossover**

الـ **Router** والـ **PC** والـ **Server** كلهم من نفس النوع من ناحية الكابل (أجهزة طرفية)، والـ **Switch** نوع مختلف. عشان كده:

</div>

```text
Router ── Switch     → Straight-Through
Switch ── PC         → Straight-Through
Switch ── Server     → Straight-Through
Switch ── Switch     → Crossover
Router ── Router     → Crossover
PC     ── PC         → Crossover
```

<div dir="rtl">

ليه؟ لأن كل جهاز بيبعت على خط معين وبيستقبل على خط تاني. لو الجهازين من نفس النوع، خط البعت عند الأول بيقابل خط البعت عند التاني، فالكابل لازم يقلب الخطوط. ولو مختلفين، الخطوط متقابلة أصلًا، فالكابل بيمشي مستقيم.

</div>

___
<br>

# Site A Topology

## توبولوجي الموقع الأول

```text
        R1 ────────────── R2
                          ├──── SW1
                          └──── SW2

SW1 ══(crossover)══ SW2
SW1 ══(crossover)══ SW3 ── PC1
SW2 ══(crossover)══ SW4 ── PC2
```

<div dir="rtl">

الخط المزدوج (══) معناه كابل **Crossover**، والخط المفرد (──) معناه **Straight-Through**.

قائمة الوصلات كاملة:

</div>

**Straight-Through**

```text
R2 ── SW1
R2 ── SW2
SW3 ── PC1
SW4 ── PC2
```

**Crossover**

```text
SW1 ── SW2
SW1 ── SW3
SW2 ── SW4
```

___
<br>

# Site B Topology

## توبولوجي الموقع التاني

<div dir="rtl">

نفس الفكرة، لكن الموقع ده فيه سيرفر مع المستخدمين.

</div>

**Straight-Through**

```text
R4 ── SW5
R4 ── SW6
SW7 ── PC3
SW8 ── Server
```

**Crossover**

```text
SW5 ── SW6
SW5 ── SW7
SW6 ── SW8
```

___
<br>

# Distance Changes Everything

## المسافة بتغير كل حاجة

<div dir="rtl">

الكابل النحاس (**Copper**) شغال تمام، لكن لمسافة محدودة. لما المسافة تكبر، النحاس بيبقى مش عملي، وندخل في الألياف الضوئية (**Fiber Optic**).

في اللاب ده فيه ثلاث وصلات بين راوترات بمسافات مختلفة:

</div>

| Connection | Distance | Cable | ليه |
|---|---|---|---|
| R1 → R2 | 50 m | Copper (STP/UTP) | مسافة قصيرة جوه نفس المكان |
| R3 → R4 | 250 m | **Multi-Mode Fiber** | مسافة متوسطة بين مبنيين |
| R1 → R3 | 3 km | **Single-Mode Fiber** | مسافة طويلة |

<div dir="rtl">

الفرق بين النوعين مش في الشكل، هو في القلب نفسه. الـ **Multi-Mode** فيه قلب أوسع والضوء بيتنقل بأكتر من مسار، فبيشتغل لمسافات متوسطة وتكلفته أقل. الـ **Single-Mode** فيه قلب رفيع جدًا والضوء بيمشي في مسار واحد، فبيقطع كيلومترات بأقل فقد في الإشارة، وتكلفته أعلى.

</div>

___
<br>

# Cable Selection Summary

## ملخص اختيار الكابلات

| Connection | Cable |
|---|---|
| Router to Switch | Straight-Through |
| Switch to PC | Straight-Through |
| Switch to Server | Straight-Through |
| Switch to Switch | Crossover |
| Short distance (under 100 m) | Copper Ethernet |
| Medium distance (building to building) | Multi-Mode Fiber |
| Long distance (kilometers) | Single-Mode Fiber |

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| Physical Layer | الطبقة الأولى، النقل الفعلي للبتات |
| Straight-Through | كابل بنفس الترتيب على الطرفين |
| Crossover | كابل بيقلب خطوط الإرسال والاستقبال |
| UTP | كابل نحاسي مجدول غير محمي |
| STP | كابل نحاسي مجدول محمي |
| Fiber Optic | كابل ألياف ضوئية |
| Single-Mode | ألياف بمسار ضوء واحد، مسافات طويلة |
| Multi-Mode | ألياف بأكتر من مسار، مسافات متوسطة |
| Auto-MDIX | خاصية بتخلي المنفذ يظبط نفسه |

___
<br>

# Quick Review

## مراجعة سريعة

**Which cable connects a switch to a PC?**
**Straight-Through**، لأن الجهازين مختلفين في النوع.

**Which cable connects two switches?**
**Crossover**، لأن الجهازين من نفس النوع.

**Why use fiber instead of copper?**
لأن النحاس بيضعف بعد مسافة محدودة، والألياف بتحمل مسافات أطول وسرعات أعلى.

**Multi-Mode or Single-Mode for 3 km?**
**Single-Mode**، لأنه مصمم للمسافات الطويلة.

**Multi-Mode or Single-Mode between two buildings?**
**Multi-Mode**، مسافة متوسطة وتكلفة أقل.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تعكس القاعدة.** القاعدة مش "السويتش دائمًا Straight". القاعدة بتقارن الجهازين. Switch مع Switch = Crossover، Switch مع PC = Straight.

**2. تنسى إن الكابل النحاسي له حد.** الـ Ethernet النحاسي بيشتغل لحد 100 متر تقريبًا. بعد كده لازم ألياف أو جهاز بيقوي الإشارة.

**3. تختار Single-Mode لمجرد إنه "أحسن".** هو أحسن في المسافة، لكن أغلى وأدق في التركيب. استخدامه في مسافة قصيرة هدر فلوس.

**4. تفتكر إن الترتيب في اللاب هو الترتيب الحقيقي.** في أجهزة حديثة فيه خاصية اسمها **Auto-MDIX** بتخلي المنفذ يكتشف نوع الكابل ويظبط نفسه، فالسويتش بيشتغل بكابل Straight مع سويتش تاني. الدرس لسه مهم، لأنك بتفهم ليه القاعدة موجودة أصلًا.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

<div dir="rtl">

الطبقة الأولى مش تفاصيل. كابل غلط أو مسافة طويلة على نحاس، ومعاك شبكة بتقع من غير أي رسالة خطأ واضحة.

</div>

> **Right cable, right distance, right job.**
>
> **الكابل الصح، المسافة الصح، الشغل الصح.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

تخيل إنك بتوصل أجهزة في شركة، ومعاك كراتين كابلات. مش كل كابل بيعمل كل حاجة، وفيه قاعدة واحدة هتحل معاك معظم الاختيارات.

القاعدة ببساطة: لو الجهازين مختلفين، كابل عادي مستقيم. لو الجهازين نفس النوع، كابل متعكوس.

يعني الراوتر والسويتش مختلفين، فبينهم كابل مستقيم. السويتش والكمبيوتر مختلفين، برضه مستقيم. لكن سويتش وسويتش؟ الاتنين بيبعتوا على نفس الخطوط، فمحتاج كابل بيعكس الخطوط عشان الإرسال يقابل الاستقبال.

طيب والمسافة؟ لو المكانين جنب بعض، النحاس كفاية. لو بتوصل بين مبنيين، بتبدأ تفكر في ألياف متعددة المسارات، والضوء فيها بيمشي في أكتر من اتجاه. ولو المسافة كيلومترات، بتبقى ألياف مسار واحد، اللي هي أغلى وأدق، لأن الضوء بيمشي في خط واحد رفيع من غير ما يتشتت.

في اللاب ده عملنا بالظبط كده: 50 متر بين راوترين بكابل نحاسي، 250 متر بين مبنيين بألياف متعددة، و3 كيلومتر بين موقعين بألياف مسار واحد.

الحاجة اللي لازم تخرج بيها: الشبكة مش بتبدأ من الإعدادات. بتبدأ من الكابل. ولو الكابل غلط، مش هتلاقي رسالة بتقولك "الكابل غلط"، هتلاقي الشبكة مش شغالة وهتقعد تدور ساعات. عشان كده اللاب ده بسيط في شكله ومهم جدًا في أساسه.

</div>

___
<br>

<div dir="rtl">

**المصدر:** اللاب ده متبني على Day 02 من ريبو https://github.com/TushanDorsey/Network-Engineering-Labs-CCNA-2026 ، واتعادت صياغته وشرحه بالعربي.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
