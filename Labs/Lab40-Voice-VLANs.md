<img src="../Assets/Lab40-Voice-VLANs-By-Bx2.png">

# Lab 40 — Voice VLANs and Router-on-a-Stick

## لاب 40 — الـ Voice VLANs والـ ROAS

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 50 – 60 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

تليفونات الـ IP مش زي الكمبيوترات. هي بتحتاج شبكة منفصلة (VLAN) للصوت، والكمبيوتر بيشتغل على شبكة تانية للبيانات. والاتنين بيعدوا من نفس البورت.

الـ **voice VLAN** بيخلي التليفون يتعرف على الـ VLAN الخاصة بيه، والـ **router-on-a-stick (ROAS)** بيخلي راوتر واحد يتوصل بين الـ VLANs.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
   PC1 ──┐                    ┌── PH1 (voice)
         ├── SW1 ── G0/1 ── R1 (ROAS)
   PC2 ──┘                    └── PH2 (voice)

   VLAN 10 = Data   VLAN 20 = Voice
```

| VLAN | Purpose | Network |
|---|---|---|
| 10 | Data | 192.168.10.0/24 |
| 20 | Voice | 192.168.20.0/24 |

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Create the VLANs**

```cisco
SW1(config)#vlan 10
SW1(config-vlan)#name DATA
SW1(config-vlan)#vlan 20
SW1(config-vlan)#name VOICE
```

**Step 2 — Access ports with voice VLAN**

```cisco
SW1(config)#interface g1/0/2
SW1(config-if)#switchport mode access
SW1(config-if)#switchport access vlan 10
SW1(config-if)#switchport voice vlan 20
```

<div dir="rtl">

الأمرين دول بيخلّوا البورت يفهم إن فيه كمبيوتر وتليفون على نفس الكابل. الكمبيوتر في VLAN 10، والتليفون في VLAN 20. **CDP** بيبلغ التليفون بالـ voice VLAN.

</div>

**Step 3 — Trunk to the router**

```cisco
SW1(config)#interface g0/1
SW1(config-if)#switchport mode trunk
SW1(config-if)#switchport trunk allowed vlan 10,20
```

**Step 4 — Router-on-a-stick subinterfaces**

```cisco
R1(config)#interface g0/0.10
R1(config-subif)#encapsulation dot1Q 10
R1(config-subif)#ip address 192.168.10.1 255.255.255.0

R1(config)#interface g0/0.20
R1(config-subif)#encapsulation dot1Q 20
R1(config-subif)#ip address 192.168.20.1 255.255.255.0
```

<div dir="rtl">

كل subinterface بتمثل VLAN. الراوتر بيشوف واجهتين منطقيتين على نفس الكابل.

</div>

**Step 5 — Trust the voice traffic (QoS)**

```cisco
SW1(config)#interface g1/0/2
SW1(config-if)#mls qos trust cos
SW1(config-if)#switchport priority extend trust
```

<div dir="rtl">

الـ voice traffic بياخد أولوية. السويتش بيثق في الـ CoS اللي جاي من التليفون.

</div>

**Step 6 — Verify**

```cisco
SW1#show vlan brief
show interfaces g1/0/2 switchport
show cdp neighbors
```

```text
Port     Name           Status       Vlan    Duplex Speed Type
G1/0/2                  connected    10       a-full a-100 10/100/1000BaseTX
G1/0/2                  connected    20       a-full a-100 IP Phone
```

<div dir="rtl">

البورت ظهر على الاتنين: VLAN 10 للكمبيوتر و VLAN 20 للتليفون. ده يعني الـ voice VLAN شغالة.

</div>

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| Voice VLAN | VLAN مخصصة للصوت |
| ROAS | راوتر على عصاية (واجهات منطقية) |
| Subinterface | واجهة منطقية على واجهة فيزيائية |
| CoS | أولوية الطبقة الثانية |
| switchport voice vlan | تعريف الـ voice VLAN على البورت |

___
<br>

# Quick Review

## مراجعة سريعة

**Why separate voice from data?**
الصوت بيحتاج أولوية وجودة أعلى، والفصل بيسهل ده.

**Which command tells the phone its VLAN?**
`switchport voice vlan`.

**How does ROAS route between VLANs?**
بواجهات منطقية على واجهة فيزيائية واحدة.

**Which protocol tells the phone the voice VLAN?**
CDP.

**Why trust CoS on the port?**
عشان الصوت ياخد أولوية.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تنسى `switchport voice vlan`.** التليفون هيكون في نفس VLAN الكمبيوتر.

**2. تحط voice VLAN على بورت trunk.** هي للـ access ports بس.

**3. تنسى `encapsulation dot1Q` في الـ ROAS.**

**4. تفتكر إن ROAS بيوصل بين أكتر من VLAN بدون ترنك.** محتاج trunk من السويتش للراوتر.

**5. تنسى QoS.** الصوت هيتقطع لو الشبكة مزدحمة.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **One cable, two networks, voice gets priority.**
>
> **كابل واحد، شبكتين، والصوت ليه الأولوية.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

تخيل إنك في شركة وكل موظف عنده تليفون ولابتوب على نفس المكتب، ونفس الكابل. مش معقول تعدي سلكين. الحل: البورت بيفهم إن فيه جهازين، وكل واحد في شبكته.

التليفون بياخد **voice VLAN** (مثلاً 20)، واللابتوب بياخد **data VLAN** (مثلاً 10). الاتنين على نفس الكابل.

الراوتر مش متوصل بكابل لكل VLAN. هو متوصل بكابل واحد، والـ ROAS بيقسمه لواجهات منطقية، كل واحدة ليها VLAN.

وحاجة مهمة: الصوت مش زي التحميل. لو حملت ملف كبير والصوت اتقطع، المكالمة بوظت. عشان كده السويتش بيثق في أولوية الصوت ويديها الأولوية.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
