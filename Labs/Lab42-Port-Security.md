<img src="../Assets/Lab42-Port-Security-By-Bx2.png">

# Lab 42 — Port Security

## لاب 42 — أمان البورتات

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 45 – 55 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

البورت اللي فاضي في السويتش مفتوح لأي حد يوصل لابتوبه وياخد عنوان. **Port Security** بيقفل البورت على جهاز واحد بـ MAC address محدد.

لو جهاز غريب وصل، السويتش بيعمل إجراء: **shutdown** يقفل البورت، **restrict** يسجل وبيفضل شغال، أو **protect** يسكت ومش بيسجل.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
   PC1 (.1) ── F0/1 ┐
   PC2 (.2) ── F0/2 ├── SW1 ── G0/1 ── SW2 ── G0/2 ── R1
   PC3 (.3) ── F0/3 ┘          10.0.0.0/24
```

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Basic port security on SW1**

```cisco
SW1(config)#interface range f0/1 - 3
SW1(config-if-range)#switchport mode access
SW1(config-if-range)#switchport port-security
SW1(config-if-range)#switchport port-security maximum 1
SW1(config-if-range)#switchport port-security violation shutdown
SW1(config-if-range)#switchport port-security aging time 60
```

<div dir="rtl">

- `port-security` بيفعّل الخاصية
- `maximum 1` يعني جهاز واحد بس
- `violation shutdown` يعني البورت يتقفل لو حد غريب وصل
- `aging time 60` يعني العنوان بيتنسى بعد 60 دقيقة

</div>

**Step 2 — Sticky MAC (learn it automatically)**

```cisco
SW1(config)#interface f0/1
SW1(config-if)#switchport port-security mac-address sticky
```

<div dir="rtl">

بدل ما تكتب الـ MAC بإيدك، السويتش بيتعلم أول جهاز يوصل ويحفظه. لو الجهاز اتغير، البورت يقفل.

</div>

**Step 3 — Static MAC (you write it yourself)**

```cisco
SW1(config)#interface f0/2
SW1(config-if)#switchport port-security mac-address 0001.64B2.1A2B
```

**Step 4 — Check the table**

```cisco
SW1#show port-security
show port-security interface f0/1
show port-security address
```

```text
Port     MaxSecureAddr  CurrentAddr  SecurityViolation  Security Action
Fa0/1    1              1            0                  Shutdown
Fa0/2    1              1            0                  Shutdown
Fa0/3    1              1            0                  Shutdown
```

**Step 5 — Trigger a violation**

<div dir="rtl">

وصّل جهاز غريب على F0/1. البورت هيقفل لوحده.

</div>

```cisco
SW1#show interfaces f0/1
```

```text
FastEthernet0/1 is down, line protocol is down (err-disabled)
```

**Step 6 — Recover the port**

```cisco
SW1(config)#interface f0/1
SW1(config-if)#shutdown
SW1(config-if)#no shutdown
```

<div dir="rtl">

البورت في حالة **err-disabled** مش بيرجع لوحده. لازم تدخله shutdown وبعدين no shutdown.

</div>

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| Port Security | قفل البورت على أجهزة معينة |
| Sticky MAC | تعلم العنوان تلقائيًا |
| Violation Mode | إجراء المخالفة (shutdown / restrict / protect) |
| err-disabled | البورت مقفول بسبب مخالفة |
| Aging | مدة نسيان العنوان |

___
<br>

# Quick Review

## مراجعة سريعة

**What does port security do?**
بيقفل البورت على عدد معين من الأجهزة بـ MAC.

**Which is the strictest violation mode?**
shutdown.

**How does sticky MAC work?**
السويتش بيتعلم أول جهاز ويحفظه.

**How do you bring an err-disabled port back?**
shutdown وبعدين no shutdown.

**What does aging do?**
بينسى العنوان بعد مدة محددة.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تنسى `switchport mode access`.** الـ port-security مش بتشتغل على trunk.

**2. تحط maximum أكتر من الأجهزة الفعلية.** أي حد يوصل جهازه.

**3. تنسى إن err-disabled محتاج إعادة تشغيل يدوية.**

**4. تستخدم shutdown في مكان مش لازم.** restrict أقل صرامة.

**5. تنسى حفظ الـ sticky MACs في الإعدادات.**

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **One port, one device, and the wrong device gets locked out.**
>
> **بورت واحد وجهاز واحد، والجهاز الغلط بيتقفل.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

تخيل باب شقة بيفتح بمفتاح واحد. لو حد جاب مفتاح تاني، الباب يقفل خالص ومحدش يدخل.

ده الـ port security. البورت بيفتح لجهاز واحد بس، والسويتش بيفتكر الـ MAC بتاعه.

فيه طريقتين تحدد بيهم الجهاز: إما تكتب الـ MAC بإيدك، أو تقول للسويتش "اتعلم أول جهاز يوصل واحفظه". التانية اسمها **sticky**.

ولو جهاز غريب وصل، السويتش بياخد إجراء. **shutdown** بيقفل البورت خالص. **restrict** بيسجل المخالفة وبيفضل شغال. **protect** بيسكت ومش بيسجل.

ولو البورت اتقفل، مش بيرجع لوحده. لازم تدخله وتقوله shutdown وبعدين no shutdown.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
