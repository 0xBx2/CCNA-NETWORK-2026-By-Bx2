<img src="../Assets/Lab35-Syslog-By-Bx2.png">

# Lab 35 — Syslog Configuration and Centralized Network Logging

## لاب 35 — إعداد الـ Syslog وتجميع السجلات في مكان واحد

> **Level:** Beginner · **Tool:** Cisco Packet Tracer · **Time:** 40 – 50 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

كل جهاز في الشبكة بيسجل أحداث، لكن السجل ده بيروح لو الجهاز اتعمله restart. لو عندك سيرفر واحد بيجمع السجلات من كل الأجهزة، تقدر تراجع أي حاجة حصلت في أي وقت.

الـ **Syslog** هو الطريقة القياسية لده، واللاب هنا بيعلمك تظبطه على راوتر، وترسل السجلات لسيرفر، وتراقبهم من بعيد.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
   PC2 (console) ── R1 ── SW1 ── PC1 (telnet client)
                     │      └──── SRV1 (Syslog server)
                  192.168.1.1/24
```

| Device | Interface | IPv4 | Role |
|---|---|---|---|
| R1 | G0/0 | 192.168.1.1/24 | الراوتر المُدار |
| PC1 | Fa0 | 192.168.1.12/24 | عميل telnet |
| SRV1 | Fa0 | 192.168.1.100/24 | سيرفر Syslog |
| PC2 | Console | - | وصول مباشر للراوتر |

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Access the router and generate a message**

```text
Username: bx2admin
Password: ccna
Enable password: ccna
```

```cisco
R1(config)#interface g0/0
R1(config-if)#shutdown
```

<div dir="rtl">

بمجرد ما تقفل الواجهة، رسالة **LINK-5-CHANGED** هتظهر على الشاشة. دي أول رسالة syslog هتشوفها.

</div>

**Step 2 — Send logs to the server**

```cisco
R1(config)#logging host 192.168.1.100
R2(config)#logging trap informational
R1(config)#logging console
R1(config)#service timestamps log datetime
```

<div dir="rtl">

- `logging host` بيرسل السجلات للسيرفر
- `logging trap` بتحدد مستوى الرسائل اللي بتتبعت (informational = 6)
- `service timestamps` بيضيف التاريخ والوقت لكل رسالة
- `logging console` بيخليهم يظهروا على الكونسول

</div>

**Step 3 — Check the levels**

```text
0  emergencies   (الأشد خطورة)
1  alerts
2  critical
3  errors
4  warnings
5  notifications
6  informational
7  debugging     (الأقل)
```

<div dir="rtl">

لو حطيت `logging trap debugging` هيجيلك كل حاجة. لو حطيت `logging trap warnings` هيجيلك warnings وما فوقها بس. كل ما الرقم يقل كل ما الرسائل تكون أهم.

</div>

**Step 4 — Verify on the server**

<div dir="rtl">

من SRV1، افتح خدمة **Syslog** وهتلاقي الرسائل واصلة من R1. كل مرة تقفل وتفتح الواجهة، رسالتين جداد هيوصلوا.

</div>

**Step 5 — Verify locally**

```cisco
R1#show logging
```

```text
Console logging: enabled
Monitor logging: enabled
Buffer logging: enabled
Trap logging: level informational, 6 message lines logged
    Logging to 192.168.1.100
```

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| Syslog | بروتوكول تجميع السجلات |
| Severity Level | درجة خطورة الرسالة (0-7) |
| Trap | مستوى الرسائل المُرسلة |
| Timestamp | وقت الرسالة |
| Console / Monitor / Buffer | أماكن عرض الرسائل |

___
<br>

# Quick Review

## مراجعة سريعة

**Which command sends logs to a server?**
`logging host <IP>`.

**What does `logging trap` set?**
مستوى الرسائل اللي بتتبعت للسيرفر.

**Which level is the most severe?**
0 (emergencies).

**How do you add date and time to each message?**
`service timestamps log datetime`.

**Where do local logs live?**
في الـ buffer، وتضيع مع restart.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تنسى `service timestamps`.** الرسائل من غير وقت مش مفيدة.

**2. تحط trap على debugging.** السيرفر بيتغرق برسائل ملهاش لازمة.

**3. تفتكر إن logging host بيبعت كل حاجة.** بيبعت اللي trap حددته بس.

**4. تنسى إن الرسائل على الكونسول مختلفة عن السيرفر.**

**5. تفتكر إن السجل بيفضل بعد restart.** البافر بيضيع، السيرفر هو اللي بيفضل.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **A log you can't reach is a log that doesn't exist.**
>
> **سجل مش قادر توصله، يبقى سجل مش موجود.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

تخيل إن كل جهاز في الشركة بيكتب في ورقة خاصة بيه كل حاجة بتحصل. لو عايز تعرف إيه اللي حصل امبارح، هتفضل تفتح كل جهاز وتدور. ولو الجهاز وقع، الورقة ضاعت.

الـ Syslog بيعمل نسخة مركزية: سيرفر واحد بياخد السجلات من كل الأجهزة. كل رسالة ليها مستوى خطورة، من 0 لـ 7. انت بتقول "ابعتلي اللي أهم من كذا"، والباقي يفضل محلي.

في اللاب ظبطنا R1 يبعت لـ SRV1، وكل ما تقفل وتفتح واجهة، السيرفر بيسجل. وفتحنا timestamps عشان كل رسالة تبقى معرفة بوقتها.

ولو عندك لوجات من غير وقت، بتبقى زي محضر شرطة من غير تاريخ. مش هتعرف مين حصل الأول.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
