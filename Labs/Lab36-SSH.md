<img src="../Assets/Lab36-SSH-By-Bx2.png">

# Lab 36 — SSH: Secure Remote Access and Management

## لاب 36 — الـ SSH: الوصول الآمن للأجهزة عن بعد

> **Level:** Beginner · **Tool:** Cisco Packet Tracer · **Time:** 40 – 50 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

**Telnet** بيبعت كل حاجة نص واضح، حتى كلمة السر. أي حد بيشم الشبكة يقدر يقراها.

**SSH** بيشفر الجلسة كلها. والفرق بينهم هو الفرق بين تبعت رسالة في ظرف مفتوح وظرف مقفول.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
   PC1 ── SW1 ── R1 ── 10.0.0.0/30 ── R2 ── SW2 ── Laptop1
              192.168.1.0/24                192.168.2.0/24
```

| Device | Interface | Address |
|---|---|---|
| PC1 | NIC | 192.168.1.1/24 |
| R1 | G0/1 | 192.168.1.254/24 |
| R1 | G0/0 | 10.0.0.1/30 |
| R2 | G0/0 | 10.0.0.2/30 |
| R2 | G0/1 | 192.168.2.254/24 |
| SW1 | VLAN 1 | 192.168.1.253/24 |
| SW2 | VLAN 1 | 192.168.2.253/24 |

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Hostname and domain name**

```cisco
R1(config)#hostname R1
R1(config)#ip domain-name bx2.lab
```

<div dir="rtl">

الـ SSH محتاج **hostname** و **domain name** قبل ما يقدر يعمل مفاتيح التشفير. الاتنين بيتدخلوا في بناء المفتاح.

</div>

**Step 2 — Generate the RSA keys**

```cisco
R1(config)#crypto key generate rsa
```

```text
The name for the keys will be: R1.bx2.lab
Choose the size of the key modulus in the range of 360 to 4096: 2048
```

<div dir="rtl">

اختار 2048. لازم يكون **1024 على الأقل** عشان تشغل SSH version 2. أي حاجة أقل بتديك version 1 بس.

</div>

**Step 3 — Lock SSH to version 2**

```cisco
R1(config)#ip ssh version 2
```

**Step 4 — Create the login user**

```cisco
R1(config)#username bx2admin secret ccna2026
R1(config)#enable secret ccna2026
```

<div dir="rtl">

استخدم `secret` مش `password`. الـ `secret` بتتخزن مشفرة، والـ `password` بتتخزن ضعيفة التشفير.

</div>

**Step 5 — VTY lines**

```cisco
R1(config)#line vty 0 15
R1(config-line)#login local
R1(config-line)#transport input ssh
R1(config-line)#exit
```

<div dir="rtl">

`transport input ssh` بيمنع telnet تمامًا. لو عايز تسمح بالاتنين، اكتب `transport input ssh telnet`.

</div>

**Step 6 — Verify and connect**

```cisco
R1#show ip ssh
show ssh
```

```text
SSH Enabled - version 2.0
```

```text
PC1>ssh -l bx2admin 192.168.1.254
```

**Step 7 — Do the same on the switches**

```cisco
SW2(config)#ip domain-name bx2.lab
SW2(config)#crypto key generate rsa
SW2(config)#ip ssh version 2
SW2(config)#line vty 0 15
SW2(config-line)#login local
SW2(config-line)#transport input ssh
```

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| SSH | بروتوكول وصول مشفر |
| Telnet | بروتوكول وصول نص واضح |
| RSA Key | مفتاح التشفير |
| VTY | خطوط الوصول عن بعد |
| login local | استخدام حسابات الراوتر نفسه |

___
<br>

# Quick Review

## مراجعة سريعة

**Why is SSH better than Telnet?**
بيشفر الجلسة، والـ telnet بيبعت نص واضح.

**Which commands must run before generating RSA keys?**
`hostname` و `ip domain-name`.

**What is the minimum key size for SSH version 2?**
1024.

**Which command enables SSH only?**
`transport input ssh` على خطوط VTY.

**How do you check SSH is enabled?**
`show ip ssh`.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تنسى `ip domain-name`.** الـ crypto key مش هيشتغل.

**2. تختار key صغير.** SSH v2 محتاج 1024 على الأقل.

**3. تستخدم `password` بدل `secret`.** ضعيف التشفير.

**4. تنسى `login local`.** الجهاز مش هيسأل عن اسم مستخدم أصلاً.

**5. تسيب `transport input` على `all`.** Telnet لسه شغال.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **Encrypt the session, or don't manage remotely.**
>
> **شفر الجلسة، أو متديرش عن بعد.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

تخيل إنك بتكلم حد في التليفون ومحدش قادر يسمعك. ده الـ SSH. أما الـ Telnet فزي ما تكون بتتكلم بصوت عالي في الشارع وكل اللي حواليك سامعك.

عشان تشغل SSH على راوتر Cisco محتاج تلات حاجات أساسية: hostname، domain name، ومفتاح RSA. من غيرهم مفيش تشفير.

المفتاح هو اللي بيشفر الجلسة. لما الراوتر يعمل `crypto key generate rsa` بيطلع مفتاحين، واحد عام وواحد خاص. العام بيتشارك، والخاص بيفضل سر.

ولازم تقول للراوتر "استقبل SSH بس" على خطوط الـ VTY، وإلا التلنت لسه شغال.

وفي الآخر لما تتصل من PC، الجهاز بيسألك اسم المستخدم وكلمة السر، والجلسة كلها مشفرة.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
