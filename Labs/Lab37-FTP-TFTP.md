<img src="../Assets/Lab37-FTP-TFTP-By-Bx2.png">

# Lab 37 — FTP and TFTP: Cisco IOS File Transfer and Upgrade

## لاب 37 — الـ FTP والـ TFTP: نقل ملفات الـ IOS والترقية

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 45 – 55 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

كل راوتر Cisco فيه نظام تشغيل (**IOS**) بيتخزن على ذاكرة **flash**. أحيانًا بتحتاج تنقله لمكان أمان، أو ترفع إصدار جديد.

الاتنين بيتعملوا بـ **FTP** أو **TFTP**. الفرق الأساسي: الـ FTP بيستخدم TCP ومحتاج اسم مستخدم وكلمة سر، والـ TFTP بيستخدم UDP ومحتاج بس العنوان واسم الملف.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
   SRV1 ── SW1 ── R1 ── 192.168.12.0/30 ── R2
   10.0.0.1    10.0.0.254/24
```

| Device | Interface | Address |
|---|---|---|
| SRV1 | NIC | 10.0.0.1/24 |
| R1 | G0/1 | 10.0.0.254/24 |
| R1 | G0/0 | 192.168.12.1/30 |
| R2 | G0/0 | 192.168.12.2/30 |

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Check connectivity**

```cisco
R1#ping 10.0.0.1
```

```text
Success rate is 100 percent (5/5)
```

**Step 2 — Back up the running IOS to TFTP**

```cisco
R1#copy flash: tftp:
Source filename []? c2900-universalk9-mz.SPA.155-3.M4a.bin
Address or name of remote host []? 10.0.0.1
Destination filename [c2900-universalk9-mz.SPA.155-3.M4a.bin]?
```

<div dir="rtl">

الملف بيتخزن على السيرفر. ده **backup** لو حصل حاجة غلط في الترقية.

</div>

**Step 3 — Back up the running configuration**

```cisco
R1#copy running-config tftp:
Address or name of remote host []? 10.0.0.1
Destination filename [r1-confg]?
```

**Step 4 — Pull a new IOS from FTP**

```cisco
R1#copy ftp: flash:
Address or name of remote host []? 10.0.0.1
Source filename []? c2900-universalk9-mz.SPA.155-3.M4a.bin
Destination filename [c2900-universalk9-mz.SPA.155-3.M4a.bin]?
Username: bx2admin
Password: ccna
```

<div dir="rtl">

لاحظ الفرق: FTP طلب اسم مستخدم وكلمة سر، TFTP طلب بس العنوان والملف. ده لأن FTP محمي وTFTP مفتوح.

</div>

**Step 5 — Check the flash**

```cisco
R1#show flash:
```

**Step 6 — Set the boot image and verify**

```cisco
R1(config)#boot system flash:c2900-universalk9-mz.SPA.155-3.M4a.bin
R1#copy running-config startup-config
R1#show version
```

```text
System image file is "flash:c2900-universalk9-mz.SPA.155-3.M4a.bin"
```

<div dir="rtl">

`boot system` بيقول للراوتر يشغل الصورة دي بعد restart. لو مش كاتبها، الراوتر هيشغل أول صورة يلاقيها في الـ flash.

</div>

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| FTP | بروتوكول نقل ملفات محمي باسم مستخدم |
| TFTP | بروتوكول نقل ملفات بسيط ومفتوح |
| IOS | نظام تشغيل أجهزة Cisco |
| Flash | ذاكرة التخزين الداخلية |
| boot system | أمر اختيار صورة التشغيل |

___
<br>

# Quick Review

## مراجعة سريعة

**What is the main difference between FTP and TFTP?**
FTP محمي باسم مستخدم وكلمة سر وبـ TCP، TFTP مفتوح وبـ UDP.

**Which command copies the running IOS to a server?**
`copy flash: tftp:`.

**How do you back up the running configuration?**
`copy running-config tftp:`.

**Which command selects the IOS image at boot?**
`boot system flash:<file>`.

**Why back up before upgrading?**
عشان لو الإصدار الجديد فيه مشكلة، ترجع للقديم.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تنسى تاخد backup للـ config قبل الترقية.**

**2. تستخدم TFTP على شبكة برّه.** مفتوح بالكامل، أي حد يقدر ياخد الملف.

**3. تنسى `boot system`.** الراوتر يرجع للصورة القديمة.

**4. تنسى حفظ الإعدادات بعد `boot system`.** `copy running-config startup-config`.

**5. ترفع صورة أكبر من المساحة.** شوف المساحة الفاضلة بـ `show flash:` الأول.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **Back up first, upgrade second, verify always.**
>
> **خد نسخة الأول، رقّي بعدين، وتأكد دايمًا.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

تخيل إنك بترقي ويندوز على لابتوبك. مش هترقي من غير ما تاخد نسخة احتياطية من ملفاتك، صح؟ نفس الحكاية مع الراوتر.

الـ FTP والـ TFTP هما الأداتين اللي بننقل بيهم ملفات الـ IOS. الفرق بينهم بسيط: الـ FTP محمي بكلمة سر، والـ TFTP مفتوح. عشان كده الـ TFTP مناسب جوه الشبكة بس، والـ FTP ينفع في أي مكان.

الترتيب الصحيح: خد نسخة من الـ IOS الحالي على السيرفر، خد نسخة من الـ config، بعدين حمّل الإصدار الجديد، وبعدين قول للراوتر يستخدمه.

ولو نسيت `boot system`، الراوتر يرجع يشغل الصورة القديمة وتقعد ساعة تدور ليه الترقية ما ظهرتش.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
