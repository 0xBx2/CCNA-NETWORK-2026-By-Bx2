<img src="../Assets/Lab38-Static-NAT-By-Bx2.png">

# Lab 38 — Static NAT

## لاب 38 — الترجمة الثابتة للعناوين

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 45 – 55 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

العناوين الخاصة (زي 172.16.0.1) مش بتتوجه على الإنترنت. الراوتر اللي على الحدود بيعمل **NAT**: بياخد عنوانك الخاص ويحوله لعنوان عام قبل ما يبعت.

**Static NAT** يعني علاقة واحد لواحد: كل عنوان داخلي ليه عنوان عام ثابت. العلاقة دي بتفضل محفوظة دايمًا.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
   PC1 PC2 PC3 ── R1 ── 203.0.113.0/30 ── Internet Router ── Server (8.8.8.8)
              172.16.0.0/24
```

| Device | Interface | IP |
|---|---|---|
| PC1 | NIC | 172.16.0.1/24 |
| PC2 | NIC | 172.16.0.2/24 |
| PC3 | NIC | 172.16.0.3/24 |
| R1 | G0/1 | 172.16.0.254/24 |
| R1 | G0/0 | 203.0.113.1/30 |
| Internet Router | G0/0 | 203.0.113.2/30 |

| Inside Local | Inside Global |
|---|---|
| 172.16.0.1 | 100.0.0.1 |
| 172.16.0.2 | 100.0.0.2 |
| 172.16.0.3 | 100.0.0.3 |

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Prove it fails first**

```text
PC1>ping 8.8.8.8
Request timed out.
Request timed out.
Request timed out.
Request timed out.
```

<div dir="rtl">

الـ 172.16.0.1 عنوان خاص، مش بيتوجه على الإنترنت. الراوتر بيسيبه ويمرره، والسيرفر مش عارف يرجعله. الرد بيضيع.

</div>

**Step 2 — Mark the inside and outside interfaces**

```cisco
R1(config)#interface g0/1
R1(config-if)#ip nat inside
R1(config-if)#exit
R1(config)#interface g0/0
R1(config-if)#ip nat outside
```

<div dir="rtl">

الواجهة اللي رايحة للشبكة الداخلية هي **inside**، واللي رايحة للإنترنت هي **outside**. لو نسيت واحدة، الـ NAT مش هيشتغل.

</div>

**Step 3 — Create the static mappings**

```cisco
R1(config)#ip nat inside source static 172.16.0.1 100.0.0.1
R1(config)#ip nat inside source static 172.16.0.2 100.0.0.2
R1(config)#ip nat inside source static 172.16.0.3 100.0.0.3
```

**Step 4 — Verify the table**

```cisco
R1#show ip nat translations
```

```text
Pro Inside global    Inside local     Outside local    Outside global
--- 100.0.0.1        172.16.0.1       ---              ---
--- 100.0.0.2        172.16.0.2       ---              ---
--- 100.0.0.3        172.16.0.3       ---              ---
```

**Step 5 — Test again**

```text
PC1>ping 8.8.8.8
Reply from 8.8.8.8: bytes=32 time=1ms TTL=126
```

**Step 6 — Watch it happen**

```cisco
R1#debug ip nat
```

```text
NAT*: s=172.16.0.1->100.0.0.1, d=8.8.8.8
NAT*: s=8.8.8.8, d=100.0.0.1->172.16.0.1
```

<div dir="rtl">

في الـ debug هتلاقي سطرين لكل باقة: الأول بيحول المصدر من 172.16.0.1 لـ 100.0.0.1 في الطريق رايح، والتاني بيرجع العنوان في الطريق جاي.

</div>

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| NAT | ترجمة العناوين |
| Inside Local | العنوان الداخلي الخاص |
| Inside Global | العنوان العام اللي بينشاف بيه |
| Static NAT | علاقة واحد لواحد ثابتة |
| debug ip nat | متابعة الترجمة لحظة بلحظة |

___
<br>

# Quick Review

## مراجعة سريعة

**Why did the first ping fail?**
العناوين الخاصة مش بتتوجه على الإنترنت.

**What does `ip nat inside` do?**
بيميز الواجهة الداخلية.

**What is static NAT?**
ترجمة واحد لواحد ثابتة.

**Which command shows active translations?**
`show ip nat translations`.

**Why is static NAT limited?**
كل جهاز محتاج عنوان عام خاص بيه، والعناوين العامة مكلفة.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تنسى تحدد inside أو outside.** من غيرهم الـ NAT مش شغال.

**2. تقلب بينهم.** inside = الشبكة الداخلية، outside = الإنترنت.

**3. تنسى إن static NAT محتاج عنوان عام لكل جهاز.**

**4. تفتكر إن static NAT بيوزع عناوين.** هو بيترجم بس.

**5. تنسى إن الـ mapping بيفضل موجود حتى لو مفيش ترافيك.**

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **One private address, one public address, always the same pair.**
>
> **عنوان خاص وعنوان عام، ونفس الازدواج دايمًا.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

تخيل إن كل واحد في الشركة ليه اسم داخلي، زي "أحمد" و"محمد". لما حد من برّه يسأل عليهم، الاستقبال بيترجم: أحمد = رقم 100.0.0.1، محمد = رقم 100.0.0.2.

ده الـ static NAT. كل عنوان داخلي ليه عنوان عام ثابت، والعلاقة دي بتفضل محفوظة.

أول ما تشغل الـ NAT، الراوتر بيقف على الحدود ويعمل الترجمة. الباقة اللي طالعة من 172.16.0.1 بتتحول لـ 100.0.0.1، والرد اللي جاي لـ 100.0.0.1 بيرجع لـ 172.16.0.1.

أهم حاجة: لازم تعلّم الراوتر أنهي واجهة داخلي وأنهي خارجي. لو نسيت، هو مش عارف يعمل الترجمة فين.

والـ debug بيوريك ده لحظة بلحظة، سطر رايح وسطر جاي.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
