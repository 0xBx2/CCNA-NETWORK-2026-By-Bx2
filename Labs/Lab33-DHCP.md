<img src="../Assets/Lab33-DHCP-By-Bx2.png">

# Lab 33 — DHCP Server, DHCP Client, and DHCP Relay

## لاب 33 — سيرفر الـ DHCP والعميل والـ Relay

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 50 – 60 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

بدل ما تحط عنوان لكل جهاز بإيدك، سيرفر واحد بيوزع العناوين. ده **DHCP**.

المشكلة بتحصل لما الأجهزة تكون في شبكة والسيرفر في شبكة تانية. البث بتاع الـ DHCP مش بيعدي الراوتر. الحل: **DHCP Relay** بأمر `ip helper-address`.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
   PC1 ── SW1 ── R1 ── 203.0.113.0/30 ── R2 (DHCP Server) ── SW2 ── PC2
            192.168.1.0/24                    192.168.2.0/24
```

| Pool | Network | Reserved | Gateway | DNS | أول عنوان للعميل |
|---|---|---|---|---|---|
| POOL1 | 192.168.1.0/24 | .1 – .10 | 192.168.1.1 | 8.8.8.8 | 192.168.1.11 |
| POOL2 | 192.168.2.0/24 | .1 – .10 | 192.168.2.1 | 8.8.8.8 | 192.168.2.11 |
| Transit | 203.0.113.0/30 | 203.0.113.1 | - | - | 203.0.113.2 |

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Exclude the addresses you keep for yourself**

```cisco
R2(config)#ip dhcp excluded-address 192.168.1.1 192.168.1.10
R2(config)#ip dhcp excluded-address 192.168.2.1 192.168.2.10
R2(config)#ip dhcp excluded-address 203.0.113.1
```

<div dir="rtl">

الاستثناء مهم: البوابات والسويتشات والسيرفرات لازم تكون بعناوين ثابتة، مش متوزعة بالـ DHCP.

</div>

**Step 2 — Create the pools**

```cisco
R2(config)#ip dhcp pool POOL1
R2(dhcp-config)#network 192.168.1.0 255.255.255.0
R2(dhcp-config)#default-router 192.168.1.1
R2(dhcp-config)#dns-server 8.8.8.8
R2(dhcp-config)#domain-name bx2.lab
R2(dhcp-config)#exit

R2(config)#ip dhcp pool POOL2
R2(dhcp-config)#network 192.168.2.0 255.255.255.0
R2(dhcp-config)#default-router 192.168.2.1
R2(dhcp-config)#dns-server 8.8.8.8
R2(dhcp-config)#domain-name bx2.lab
```

**Step 3 — Make R1 relay the requests**

```cisco
R1(config)#interface g0/0
R1(config-if)#ip helper-address 203.0.113.2
```

<div dir="rtl">

الأمر ده بيحوّل بث الـ DHCP اللي جاي من الشبكة المحلية لباقة **unicast** رايحة للسيرفر. من غيره الأجهزة هتفضل تقول "مفيش عنوان".

</div>

**Step 4 — Verify on the server**

```cisco
R2#show ip dhcp binding
show ip dhcp pool
show ip dhcp conflict
```

```text
IP address       Client-ID/HW address    Lease expiration        Type
192.168.1.11     0001.64B2.1A2B           Dec 31 2020 12:00 AM    Automatic
```

**Step 5 — Verify on the clients**

```text
PC1>ipconfig /renew
IPv4 Address:     192.168.1.11
Default Gateway:  192.168.1.1
DNS Server:       8.8.8.8
```

```text
PC1>ipconfig /release
PC1>ipconfig /renew
```

**Step 6 — Troubleshoot a failed lease**

```cisco
R1#show ip interface g0/0
R2#debug ip dhcp server events
```

<div dir="rtl">

لو الأجهزة مش واخدة عنوان: شوف `ip helper-address` على واجهة الراوتر الداخلية، وشوف الاستثناءات في السيرفر، وشوف إن الشبكة متطابقة.

</div>

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| DHCP | توزيع العناوين تلقائيًا |
| Pool | مجموعة عناوين جاهزة للتوزيع |
| Lease | مدة استئجار العنوان |
| ip helper-address | تحويل البث لـ unicast للسيرفر |
| excluded-address | عناوين محجوزة مش بتتوزع |

___
<br>

# Quick Review

## مراجعة سريعة

**Why exclude the first ten addresses?**
عشان الأجهزة الثابتة (بوابات وسيرفرات) ما تتعارضش.

**Why isn't DHCP working across a router without help?**
لأن البث مش بيعدي الراوتر.

**Which command fixes that?**
`ip helper-address` على الواجهة الداخلية.

**How do you see current leases?**
`show ip dhcp binding`.

**What does the client send when it has no address?**
بث **DHCP Discover**.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تنسى الاستثناءات.** البوابة نفسها بتاخد عنوان من الـ DHCP ويحصل تعارض.

**2. تحط `ip helper-address` على الواجهة الغلط.** لازم على الواجهة اللي جاية منها الأجهزة.

**3. تحط عنوان السيرفر غلط في الـ helper.**

**4. تنسى `default-router` في الـ pool.** الأجهزة بتاخد IP من غير بوابة.

**5. تفتكر إن DHCP بيشتغل بين شبكتين لوحده.** محتاج relay.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **One server, many networks, one helper address.**
>
> **سيرفر واحد وشبكات كتير، وأمر helper واحد.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

الـ DHCP زي موظف بيوزع مفاتيح. بدل ما تدي كل واحد مفتاح بإيدك، الموظف بيديهم لوحده.

بس فيه مشكلة: الموظف قاعد في مبنى تاني (شبكة تانية). الناس في المبنى بتاعك بينادوا عليه، وهو مش سامع لأن الصوت مش بيعدي الحيطة (الراوتر). الحل إنك تحط سماعة توصّل الصوت: `ip helper-address`.

الاستثناءات كمان مهمة. الأبواب الرئيسية والغرف المهمة ليها مفاتيح ثابتة، مش من الموظف. نفس الحكاية: البوابة والسيرفرات بعناوين ثابتة.

وفي الآخر، لو الأجهزة مش واخدة عنوان، الترتيب: الـ helper موجود؟ الاستثناءات صح؟ الشبكة متطابقة؟ والـ pool فيه عناوين متاحة؟

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
