<img src="../Assets/Lab17-RSTP-By-Bx2.png">

# Lab 17 — RSTP: Root Bridge Behavior and Link Types

## لاب 17 — الـ RSTP: سلوك الجذر وأنواع الوصلات

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 35 – 45 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

الـ **STP** القديم بياخد من 30 لـ 50 ثانية عشان يستقر لما وصلة تقع. الـ **RSTP** بيقلل الوقت ده لثواني، لأنه بيشتغل بمبدأ مختلف: مش بيستنى مؤقتات، هو بيسأل جيرانه ويتفق معاهم.

اللاب ده بيركز على حاجة بتأثر على سرعة الاتفاق: **نوع الوصلة**. وصلة بين سويتشين (**Point-to-Point**) غير وصلة ورا **Hub** (**Shared**).

</div>

___
<br>

# The Topology

## التوبولوجي

```text
SW1 ── SW2 ── SW3 ── SW4
              │
            Hub0 ── Hub1
```

| Device | Role |
|---|---|
| SW1 | Root Bridge |
| SW2, SW3, SW4 | Non-root |
| Hub0, Hub1 | وسيط مشترك، بيعمل تصادم |

___
<br>

# Why Link Type Matters

## ليه نوع الوصلة مهم

<div dir="rtl">

الـ RSTP بيحاول يتفق مع الجار على طول، لكن ده سهل لما يكون فيه جهازين بس على الوصلة. لو في النص **Hub**، الوصلة بقت مشتركة، والاتفاق بيبقى أصعب، فالنظام بيرجع لسلوك أبطأ.

عشان كده الـ RSTP بيحدد النوع تلقائيًا: وصلة بين سويتشين = **Point-to-Point**، وصلة فيها Hub = **Shared**. وإنت تقدر تفرض النوع بإيدك.

</div>

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Baseline**

```cisco
show spanning-tree active
```

**Step 2 — Configure an edge port**

```cisco
interface FastEthernet0/24
switchport mode access
spanning-tree portfast
spanning-tree link-type point-to-point
```

<div dir="rtl">

المنفذ ده رايح لجهاز مستخدم، فبنخليه **edge port**. لو حبيت تفرض إنه point-to-point، الأمر التاني بيعمل كده.

</div>

**Step 3 — Compare with a shared segment**

```cisco
interface FastEthernet0/24
switchport mode access
spanning-tree portfast
```

<div dir="rtl">

على وصلة فيها **Hub**، لو ما فرضتش النوع، النظام هيكتشف إنها مشتركة. الفرق بيبان في سرعة الاستقرار.

</div>

**Step 4 — Verify**

```cisco
show spanning-tree interface fastEthernet 0/24
show running-config interface fastEthernet 0/24
```

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| RSTP | نسخة أسرع من STP |
| Point-to-Point Link | وصلة بين جهازين بس |
| Shared Link | وصلة مشتركة فيها Hub |
| Edge Port | منفذ طرفي لجهاز مستخدم |
| Link Type | نوع الوصلة اللي بيحدد سرعة الاتفاق |
| Convergence | استقرار الشبكة بعد تغيير |

___
<br>

# Quick Review

## مراجعة سريعة

**What is the main advantage of RSTP over STP?**
سرعة الاستقرار، ثواني بدل عشرات الثواني.

**What makes a link shared instead of point-to-point?**
وجود **Hub** أو وسيط مشترك على الوصلة.

**What is an edge port?**
منفذ متوصل بجهاز مستخدم، مش بسويتش.

**How do you force the link type?**
`spanning-tree link-type point-to-point` أو `shared`.

**Does an edge port still take part in STP?**
بيفضل منفذ STP، لكنه بيفتح على طول ومن غير انتظار.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تحط Hub في توبولوجي حديث.** الـ Hub بيقتل أداء RSTP لأنه بيخلي الوصلة مشتركة.

**2. تفرض point-to-point على وصلة فيها Hub.** هتخلي الـ RSTP يغلط في حساباته.

**3. تفتكر إن portfast بيشيل STP.** هو بس بيقلل الانتظار، والحماية لسه مطلوبة.

**4. تنسى إن نوع الوصلة بيأثر على وقت الاستقرار مش على الشكل النهائي.** النتيجة في الآخر واحدة، الفرق في السرعة.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **RSTP is fast because it talks, not because it waits.**
>
> **الـ RSTP سريع لأنه بيسأل، مش لأنه بيستنى.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

الـ STP القديم كان بيعتمد على مؤقتات: استنى، وبعدين قرر. وده كان بيخلي الشبكة واقفة نص دقيقة كل ما وصلة تقع.

الـ RSTP غيّر الفكرة: بدل ما يستنى، بيسأل. السويتش بيكلم جاره ويقول "إيه الأخبار عندك"، والاتفاق بيحصل في ثواني.

بس فيه شرط: الاتفاق السريع ده محتاج وصلة نظيفة بين جهازين. لو في النص Hub، الوصلة بقت مشتركة، وكل الأجهزة بتسمع بعضها في نفس الوقت، والاتفاق بيبقى فوضى، فالنظام بيرجع لطريقة أبطأ.

عشان كده في اللاب ده حطناهم جانب بعض: وصلة سويتش بسويتش، ووصلة فيها Hub. وتشوف الفرق في السلوك.

والحاجة اللي بتتنسى: منافذ المستخدمين. الجهاز بيتوصل، والمفروض يشتغل على طول. عشان كده بنحط PortFast، وبنحدد إن المنفذ edge.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
