<img src="../Assets/Lab24-HSRP-By-Bx2.png">

# Lab 24 — HSRP Gateway Redundancy: Failover, Preemption, and Virtual IPs

## لاب 24 — الـ HSRP: بوابة احتياطية وفشل وتحويل تلقائي

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 45 – 55 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

الجهاز على الشبكة عنده بوابة واحدة بس. لو الراوتر اللي شايل البوابة دي وقع، الجهاز بيبقى أعمى عن العالم كله، حتى لو فيه راوتر تاني شغال جنبه.

الـ **HSRP** بيحل المشكلة دي: راوترين بيتشاركوا في **IP افتراضي** واحد، والأجهزة بتستخدمه كبوابة. واحد بيبقى **Active** والتاني **Standby**، ولو الأول وقع التاني بياخد الشغل في ثواني.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
        ┌──── R1 (Active, pri 120) ────┐
   SW1 ─┤                              ├─ R3 ── ISP
        └──── R2 (Standby, pri 50) ────┘
          │
      PC1  PC2   gateway: 10.0.1.254
```

| Device | Role |
|---|---|
| R1 | Active HSRP router، أولوية 120، IP فعلي 10.0.1.253 |
| R2 | Standby HSRP router، أولوية 50، IP فعلي 10.0.1.252 |
| R3 | راوتر الحدود للإنترنت، مش داخل في HSRP |
| PC1 / PC2 | 10.0.1.1 و10.0.1.2، البوابة 10.0.1.254 |

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Look at the problem first**

```text
PC1>ipconfig
Default Gateway: 10.0.1.253  (R1's physical IP)
```

<div dir="rtl">

البوابة دلوقتي هي IP الراوتر نفسه. لو R1 وقع، الجهاز بيفقد الطريق. جرّب:

</div>

```text
PC1>ping 8.8.8.8
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

**Step 2 — Configure HSRP on R1 (Active)**

```cisco
interface g0/0
 standby 1 ip 10.0.1.254
 standby 1 priority 120
 standby 1 preempt
```

**Step 3 — Configure HSRP on R2 (Standby)**

```cisco
interface g0/0
 standby 1 ip 10.0.1.254
 standby 1 priority 50
```

<div dir="rtl">

الـ **group number** لازم يكون واحد (هنا 1)، والـ **virtual IP** واحد. الأولوية الافتراضية 100، فـ 120 أعلى و50 أقل.

</div>

**Step 4 — Verify**

```cisco
R1#show standby
```

```text
GigabitEthernet0/0 - Group 1 (version 2)
  State is Active
  Virtual IP address is 10.0.1.254
  Active router is local
  Standby router is 10.0.1.252
  Priority 120 (configured 120)
  Preemption enabled
```

```cisco
R2#show standby
```

```text
GigabitEthernet0/0 - Group 1 (version 2)
  State is Standby
  Virtual IP address is 10.0.1.254
  Active router is 10.0.1.253
  Standby router is local
  Priority 50 (default 100)
```

**Step 5 — Point the PCs at the virtual IP**

```text
PC1>ipconfig
Default Gateway: 10.0.1.254
```

**Step 6 — Test the failover**

```cisco
R1(config)#interface g0/0
R1(config-if)#shutdown
```

<div dir="rtl">

بعد ثواني، R2 هيبقى **Active**. ارجع لـ PC1 واعمل ping، لازم الشبكة ترجع لوحدها من غير ما تغير أي إعداد على الجهاز. ده كل الهدف من الـ HSRP.

</div>

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| Virtual IP | IP وهمي مشترك بين الراوترين |
| Virtual MAC | MAC وهمي بيبدأ بـ 0000.0c07.ac |
| Active Router | الراوتر اللي شايل الشغل |
| Standby Router | الراوتر المستني |
| Priority | الأولوية، الأعلى بيكسب |
| Preemption | الرجوع للمكان بعد ما كان وقع |

___
<br>

# Quick Review

## مراجعة سريعة

**What does HSRP give the hosts?**
بوابة افتراضية واحدة مش بتتغير، حتى لو الراوتر وقع.

**What is the default priority?**
100.

**Which router becomes Active?**
الأعلى أولوية، ولو متساويين الأعلى IP.

**What does preempt do?**
بيرجّع الراوتر لمكانه Active أول ما يرجع للشبكة.

**Which IP do the PCs use as gateway?**
الـ virtual IP، مش IP الراوتر الفعلي.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تحط البوابة على الأجهزة هي IP الراوتر الفعلي.** ساعتها الـ HSRP ملوش لازمة.

**2. تنسى preempt.** الراوتر القديم يرجع للشبكة ويفضل Standby، والشغل يفضل على الأضعف.

**3. تختلف أرقام المجموعة.** كل راوتر في عالم لوحده.

**4. تنسى إن virtual IP لازم يكون في نفس الشبكة.** غلطة بتكسر كل حاجة.

**5. تفتكر إن HSRP بيوزع الحمل.** لأ، راوتر شغال وراوتر مستني. لتوزيع الحمل فيه MHSRP أو GLBP.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **One virtual gateway, two routers behind it.**
>
> **بوابة وهمية واحدة، وراوترين وراها.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

فيه حاجة بسيطة بتوقع شبكات كتير: الأجهزة كلها بتشاور على راوتر واحد. لو الراوتر ده اتقفل، الشبكة كلها بتقف، والناس تقول "النت وقع" وهو راوتر واحد بس.

الـ HSRP بيعمل حاجة ذكية: بيدي الأجهزة عنوان وهمي، والراوترين الاتنين بيتفقوا مين اللي هيشيل الشغل. الأجهزة مش عارفة أصلاً مين شغال ومين مستني، هي بتكلم عنوان واحد وخلاص.

الأولوية هي اللي بتحدد مين يبقى Active. 120 أعلى من 100 الافتراضية، فـ R1 بياخد الشغل. وR2 بأولوية 50 مستني في الخلف.

كلمة **preempt** مهمة: معناها إن الراوتر اللي كان Active ووقع، أول ما يرجع ياخد الشغل تاني. من غيرها، لو رجع هيفضل مستني للأبد.

والاختبار الحقيقي: تعمل shutdown على R1 وتشوف PC1 بيعمل ping عادي ولا لأ. لو الشبكة رجعت لوحدها، يبقى عملت الحاجة صح.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
