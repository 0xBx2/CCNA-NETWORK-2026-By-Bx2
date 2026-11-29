<img src="../Assets/Lab30-CDP-LLDP-By-Bx2.png">

# Lab 30 — Network Discovery: CDP and LLDP

## لاب 30 — اكتشاف الشبكة: الـ CDP والـ LLDP

> **Level:** Beginner · **Tool:** Cisco Packet Tracer · **Time:** 40 – 50 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

قبل ما تعمل أي إعداد، محتاج تعرف الشبكة شكلها إيه. مين متوصل بمين، على أنهي واجهة، وأجهزة نوعها إيه.

**CDP** بروتوكول Cisco بيعمل ده تلقائيًا بين أجهزة Cisco. و**LLDP** معيار مفتوح بيعمل نفس الحاجة بين أجهزة من شركات مختلفة.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
   PC1 ── SW1 ── R1 ── R2 ── SW2 ── PC2
                   │     │
                  SW3 ── R3
```

| Device | Neighbors |
|---|---|
| R1 | R2 (G0/1)، R3 (G0/0)، SW1 (G0/2) |
| R2 | R1 (G0/0)، R3 (S0/0/0)، SW2 (G0/2) |
| R3 | R1 (G0/1)، R2 (G0/0)، SW3 (G0/0) |
| SW1 | R1 (G0/2)، PC1 (Fa0/1) |
| SW2 | R2 (G0/2)، PC2 (Fa0/1) |
| SW3 | R3 (G0/0)، PC3 (Fa0/1) |

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Check that CDP is running**

```cisco
show cdp
```

```text
Global CDP information:
        Sending CDP packets every 60 seconds
        Sending a holdtime value of 180 seconds
```

**Step 2 — See your neighbors**

```cisco
R2#show cdp neighbors
```

```text
Device ID   Local Intrf   Hold-time   Capability   Platform   Port ID
R1          Gig0/0        120         R            2911       Gig0/1
```

```cisco
R3#show cdp neighbors
```

```text
Device ID   Local Intrf   Hold-time   Capability   Platform   Port ID
R1          Gig0/1        120         R            2911       Gig0/2
R2          Gig0/2        120         R            2911       Gig0/0
```

**Step 3 — Get the details, including IPs**

```cisco
show cdp neighbors detail
```

<div dir="rtl">

الشاشة دي بتوريك **IP address** الجار ونسخة الـ IOS. وده اللي بيخليك ترسم خريطة الشبكة من غير ما تفتح كل جهاز.

</div>

**Step 4 — LLDP for non-Cisco gear**

```cisco
lldp run
show lldp
show lldp neighbors
show lldp neighbors detail
```

<div dir="rtl">

الـ LLDP مش شغال افتراضيًا على أجهزة Cisco، لازم تفعّله بأمر `lldp run`. الـ CDP شغال من الأول.

</div>

**Step 5 — Turn CDP off where it should not run**

```cisco
interface g0/0
 no cdp enable
```

<div dir="rtl">

الواجهة اللي رايحة لمزود خدمة أو شبكة برّه، الأفضل تقفل عليها CDP. البروتوكول بيكشف نوع الجهاز ونسخته، والمعلومات دي مش لازم حد برّه يشوفها.

</div>

**Step 6 — Check what CDP is doing**

```cisco
show cdp traffic
show cdp interface
```

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| CDP | بروتوكول Cisco لاكتشاف الجيران |
| LLDP | معيار مفتوح لاكتشاف الجيران |
| Neighbor | جهاز متوصل مباشرة |
| Hold-time | مدة الاحتفاظ بمعلومات الجار |
| Capability | نوع الجهاز (راوتر / سويتش) |

___
<br>

# Quick Review

## مراجعة سريعة

**What does CDP show you?**
الأجهزة المتوصلة مباشرة، الواجهات، النوع، والـ IP.

**Is CDP on by default?**
أيوه، شغال من الأول.

**Is LLDP on by default on Cisco?**
لأ، لازم `lldp run`.

**Which one works with non-Cisco devices?**
LLDP.

**Why disable CDP on an outside interface?**
عشان ما نكشفش معلومات الجهاز لشبكة برّه.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تفتكر إن CDP بيشوف الشبكة كلها.** هو بيشوف الجيران المباشرين بس.

**2. تنسى `lldp run`.** وتقعد تدور ليه LLDP مش شغال.

**3. تسيب CDP شغال على واجهة الإنترنت.** تسريب معلومات.

**4. تفتكر إن CDP بيمرر ترافيك.** هو رسائل إدارة بس.

**5. تنسى إن CDP ممكن يكون مقفول على الواجهة.** `show cdp interface` بيقولك.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **Before you configure, discover.**
>
> **قبل ما تظبط، اكتشف.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

تخيل إنك داخل شركة جديدة ومطلوب منك تصلح الشبكة. مش هتقعد تفك كل جهاز وتشوف هو متوصل بإيه. فيه بروتوكولات بتقولك ده لوحدها.

الـ CDP هو بروتوكول Cisco، كل جهاز بيبعت رسالة كل 60 ثانية يقول فيها "أنا مين، وواقف على أنهي واجهة، ونوعي إيه". الجهاز اللي جنبه بيسمع ويحفظ.

لما تكتب `show cdp neighbors` بتشوف لستة الجيران. ولو عايز تفاصيل أكتر زي الـ IP والنسخة، `show cdp neighbors detail`.

الـ LLDP نفس الفكرة بس معيار مفتوح، بيشتغل مع أجهزة مش Cisco. بس مش شغال افتراضيًا، لازم `lldp run`.

ونصيحة: على الواجهة اللي رايحة للإنترنت، اقفل CDP. مفيش لازمة إن حد برّه يعرف نوع جهازك ونسخته.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
