<img src="../Assets/Lab04-Device-Security-By-Bx2.png">

# Lab 04 — Basic Device Security & Cisco IOS Administration

## لاب 04 — تأمين الأجهزة الأساسي وإدارة Cisco IOS

> **Level:** Beginner · **Tool:** Cisco Packet Tracer · **Time:** 30 – 40 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

أول ما تدخل على جهاز Cisco جديد، تلاقيه مفتوح: أي حد يوصل للكابل يقدر يدخل ويغيّر أي حاجة. اللاب ده بياخدك في أول خطوات التأمين الأساسية: تسمية الأجهزة، وكلمات السر، وحماية كلمة السر نفسها، وحفظ الإعدادات.

كل الأوامر هنا بسيطة، لكنها الأساس اللي كل حاجة بعده مبني عليه.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
PC1 ── SW1 ── R1
```

<div dir="rtl">

جهاز راوتر وجهاز سويتش وكمبيوتر. مفيش شبكات معقدة، التركيز كله على الجهاز نفسه.

</div>

___
<br>

# Step By Step

## خطوات التنفيذ

<div dir="rtl">

**الخطوة 1 — تسمية الأجهزة**

الاسم مش رفاهية. لما يكون عندك عشر أجهزة كلهم اسمهم الافتراضي، هتضيع. الاسم بيظهر في الـ prompt وفي أي أمر بتراجعه.

</div>

```cisco
hostname R1
```

```cisco
hostname SW1
```

<div dir="rtl">

**الخطوة 2 — كلمة سر الدخول لوضع الإعداد**

</div>

```cisco
enable password CCNA
```

<div dir="rtl">

الأمر ده بيحمي وضع **Privileged EXEC**، يعني الوضع اللي بتقدر منه تعمل إعدادات. من غيره أي حد يدخل الجهاز يبقى مدير.

**الخطوة 3 — مراجعة الإعداد الحالي**

</div>

```cisco
show running-config
```

<div dir="rtl">

**الخطوة 4 — تشفير كلمات السر الظاهرة**

</div>

```cisco
service password-encryption
```

<div dir="rtl">

الأمر ده بيخلي كلمة السر تظهر مشفرة في ملف الإعدادات بدل ما تكون مكتوبة بالعادي. بس خد بالك: التشفير هنا ضعيف وقابل للفك، فهو بيمنع العين الفضولية اللي بتبص على الشاشة، مش بيمنع حد فاهم.

**الخطوة 5 — كلمة سر قوية للتشفير**

</div>

```cisco
enable secret Cisco
```

<div dir="rtl">

الـ **enable secret** بيتخزن مشفر بتشفير قوي (هاش) مش ممكن ترجع منه الكلمة الأصلية. ولو حطيت الاتنين، الـ **secret** هو اللي بيسري والـ **password** بيتجاهل.

**الخطوة 6 — إعدادات السويتش**

نفس الأوامر بتتطبق على السويتش، مع تركيز على حماية منفذ الـ **Console** لأنه أول باب يدخل منه أي حد واقف جنب الجهاز.

**الخطوة 7 — التحقق والحفظ**

</div>

```cisco
show running-config
```

```cisco
write memory
```

```cisco
copy running-config startup-config
```

<div dir="rtl">

الأمرين الأخيرين بيعملوا نفس الحاجة: نقل الإعدادات من الذاكرة المؤقتة (**Running-Config**) للذاكرة الدائمة (**Startup-Config**) عشان تفضل بعد إعادة التشغيل.

</div>

___
<br>

# The Difference That Matters

## الفرق المهم

| Command | Storage | Strength | يظهر في show run؟ |
|---|---|---|---|
| `enable password` | نص شبه مقروء | ضعيف | نعم، وبيتشفر بـ `service password-encryption` بشكل قابل للفك |
| `enable secret` | هاش | قوي | نعم، لكن كهاش مش ممكن يفك |

<div dir="rtl">

لو الراوتر عنده الاتنين، **enable secret** هو اللي بيشتغل. عشان كده الأفضل تبدأ بالـ secret على طول.

</div>

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| Hostname | اسم الجهاز |
| Privileged EXEC | وضع الإدارة الكامل |
| Enable Password | كلمة سر قديمة، تشفيرها ضعيف |
| Enable Secret | كلمة سر مشفرة بهاش قوي |
| Running-Config | الإعدادات الشغالة حاليًا |
| Startup-Config | الإعدادات المحفوظة بعد إعادة التشغيل |
| Service Password-Encryption | تشفير سطحي لكلمات السر |

___
<br>

# Quick Review

## مراجعة سريعة

**Which command gives the device a name?**
`hostname R1`

**Which is safer, enable password or enable secret?**
**enable secret**، لأنه بيتخزن كهاش مش ممكن يفك.

**What does service password-encryption actually do?**
بيخفي كلمات السر في ملف الإعدادات بتشفير ضعيف، ومش بديل عن enable secret.

**Which command saves the configuration?**
`copy running-config startup-config` أو `write memory`.

**What happens to the configuration if you reboot without saving?**
بترجع لآخر إعدادات محفوظة في **startup-config**، وكل شغل الـ running يضيع.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تحفظ الإعدادات وتنسى.** أقرب غلطة للقلب: تكمل ساعة شغل، تعمل reload، تلاقي كل حاجة رجعت. احفظ بعد كل خطوة كبيرة.

**2. تعتمد على service password-encryption كأمان.** هو تشفير شكلي بس. الأمان الحقيقي هو **enable secret** وكلمات سر قوية.

**3. تحط enable password و enable secret وتفتكر إنهم بيجمعوا.** مش بيجمعوا، الـ secret بيلغي الـ password.

**4. تنسى إن اسم الجهاز بيظهر في كل أمر.** اسم واضح بيوفر عليك وقت كبير في لاب فيه عشر أجهزة.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **Name it, lock it, save it.**
>
> **سمّيه، اقفله، احفظه.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

أول ما تفتح راوتر جديد في Packet Tracer، هو زي باب مفتوح. أي حد يقدر يدخل ويقلب الدنيا. اللاب ده أول خطوة في القفل.

أول حاجة: سمّي الجهاز. `hostname R1`. ليه؟ لأن لما يبقى عندك عشر أجهزة كلهم مكتوب عليهم Router، مش هتعرف إنت واقف في أنهي واحد. الاسم بيظهر في الـ prompt قدامك طول الوقت.

تاني حاجة: كلمة سر لدخول وضع الإدارة. `enable password CCNA` بتخلي أي حد عايز يعمل إعدادات لازم يدخل الكلمة دي. بس المشكلة إن الكلمة دي بتتخزن في ملف الإعدادات بشكل شبه مقروء، يعني أي حد يشوف الملف يقراها.

عشان كده فيه `service password-encryption`، وده بيخلي الكلمات تظهر مشفرة في الملف. لكن انتبه: التشفير ده ضعيف وممكن يفك، فهو بيحمي من اللي بيبص على الشاشة، مش من اللي فاهم.

الحل الحقيقي هو `enable secret Cisco`. ده بيتخزن كهاش، يعني دالة رياضية بتاخد الكلمة وتطلع رقم، ومفيش طريقة ترجع منه الكلمة تاني. ولو حطيت الاتنين مع بعض، الـ secret هو اللي بيشتغل والـ password بيتلغي.

آخر حاجة وهي اللي بيغلط فيها الكل: `copy running-config startup-config`. الإعدادات اللي بتكتبها عايشة في الذاكرة المؤقتة. أول ما الجهاز يعيد التشغيل، بيمسحها ويرجع لآخر نسخة محفوظة. يعني ممكن تشتغل ساعة كاملة، تعمل reload، وتلاقي كل حاجة رجعت من الأول.

القاعدة اللي تخرج بيها: سمّي، اقفل، احفظ. وكررها كل ما تخلص خطوة.

</div>

___
<br>

<div dir="rtl">

**المصدر:** اللاب ده متبني على Day 04 من ريبو https://github.com/TushanDorsey/Network-Engineering-Labs-CCNA-2026 ، واتعادت صياغته وشرحه بالعربي.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
