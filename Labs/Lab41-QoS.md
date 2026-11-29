<img src="../Assets/Lab41-QoS-By-Bx2.png">

# Lab 41 — Quality of Service: DSCP Marking and Traffic Classification

## لاب 41 — جودة الخدمة: تصنيف الحركة وتعليمها بالـ DSCP

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 45 – 55 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

مش كل ترافيك زي بعضه. الصوت محتاج يوصل بدري، والتحميل العادي يقدر يستنى. **QoS** هو الطريقة اللي بتحدد بيها مين الأول.

اللاب هنا بيعلمك **تصنيف** الحركة (class-map)، **تعليمها** بقيمة DSCP (policy-map)، وتطبيق السياسة على واجهة (service-policy).

</div>

___
<br>

# The Topology

## التوبولوجي

```text
   PC1 ── SW1 ── R1 ── 172.16.0.0/30 ── R2 ── SW2 ── SRV1
            192.168.0.0/24                10.0.0.0/24
```

| Device | Interface | Address |
|---|---|---|
| PC1 | NIC | 192.168.0.10/24 |
| R1 | G0/0/1 | 192.168.0.1/24 |
| R1 | G0/0/0 | 172.16.0.1/30 |
| R2 | G0/0/0 | 172.16.0.2/30 |
| R2 | G0/0/1 | 10.0.0.1/24 |
| SRV1 | NIC | 10.0.0.100/24 |

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Classify the traffic**

```cisco
R1(config)#class-map match-any VOICE
R1(config-cmap)#match protocol rtp audio
R1(config-cmap)#exit

R1(config)#class-map match-any WEB
R1(config-cmap)#match protocol http
R1(config-cmap)#match protocol https
R1(config-cmap)#exit
```

<div dir="rtl">

`match-any` معناها أي شرط منهم يكفي. `match-all` معناها لازم كلهم.

</div>

**Step 2 — Mark with DSCP**

```cisco
R1(config)#policy-map MARK-TRAFFIC
R1(config-pmap)#class VOICE
R1(config-pmap-c)#set ip dscp ef
R1(config-pmap-c)#exit
R1(config-pmap)#class WEB
R1(config-pmap-c)#set ip dscp af21
R1(config-pmap-c)#exit
```

<div dir="rtl">

- **EF** = Expedited Forwarding، للصوت (أعلى أولوية)
- **AF21** = Assured Forwarding 2.1، للويب (أولوية وسط)
- **BE** = Best Effort، للباقي (من غير أولوية)

</div>

**Step 3 — Apply on the interface**

```cisco
R1(config)#interface g0/0/1
R1(config-if)#service-policy input MARK-TRAFFIC
```

<div dir="rtl">

الاتجاه **input** لأنك بتعلم الترافيك لسه داخل الراوتر. لو كنت بتعمل queue أو policing بتطبق output.

</div>

**Step 4 — Verify the policy**

```cisco
R1#show policy-map interface g0/0/1
```

```text
GigabitEthernet0/0/1
  Service-policy input: MARK-TRAFFIC
    Class-map: VOICE (match-any)
      0 packets, 0 bytes
      Match: protocol rtp audio
      QoS Set
        dscp ef
```

**Step 5 — Trust or re-mark**

```cisco
R1(config)#interface g0/0/1
R1(config-if)#mls qos trust dscp
```

<div dir="rtl">

لو التليفونات بتعلم الترافيك بنفسها، الراوتر يقدر **يثق** في العلامة بدل ما يعيد تعليمها.

</div>

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| QoS | جودة الخدمة |
| class-map | تصنيف الحركة |
| policy-map | اللي هيتعمل على كل تصنيف |
| DSCP | قيمة التعليم في ترويسة IP |
| EF / AF / BE | درجات الأولوية |
| service-policy | تطبيق السياسة على الواجهة |

___
<br>

# Quick Review

## مراجعة سريعة

**What are the three MQC steps?**
class-map، policy-map، service-policy.

**What does DSCP EF mean?**
Expedited Forwarding، أعلى أولوية، للصوت.

**Why apply the policy on input?**
عشان بتعلم الترافيك لسه داخل.

**What does match-any mean?**
أي شرط يكفي للتصنيف.

**How do you see the policy on an interface?**
`show policy-map interface`.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تنسى تطبق الـ policy على واجهة.** الـ class و policy مش هيعملوا حاجة لوحدهم.

**2. تطبق output وأنت عايز mark.** الـ marking بيتعمل على input.

**3. تخلط بين match-any و match-all.**

**4. تنسى إن الـ trust بيشتغل مع أجهزة تانية.** الراوتر بيثق في اللي جاي.

**5. تفتكر إن QoS بيضيف bandwidth.** هو بيرتب الأولويات بس.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **Classify, mark, apply. Voice first.**
>
> **صنف، علّم، طبّق. الصوت أولاً.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

تخيل محطة قطار. مش كل الناس بتستنى نفس الطابور. فيه طابور للدرجة الأولى وطابور للعادي.

الـ QoS هو الطابور ده. أول حاجة بتعملها: تصنف الناس. دي الـ class-map. تقول "اللي صوت، في الفئة دي. اللي ويب، في الفئة دي".

تاني حاجة: تقرر تعمل إيه بكل فئة. دي الـ policy-map. تقول "الصوت ياخد أعلى أولوية (EF)، والويب أولوية وسط (AF21)".

تالت حاجة: تحط القاعدة على المكان اللي بيستقبل الناس. دي الـ service-policy.

من غير الخطوة التالتة، القاعدة ورقة ملهاش لازمة.

والفكرة كلها إنك مش بتزود سرعة الشبكة. انت بس بتقول مين الأول في الطابور.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
