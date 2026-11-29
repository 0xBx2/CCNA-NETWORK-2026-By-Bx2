<img src="../Assets/Lab14-VTP-Trunking-By-Bx2.png">

# Lab 14 — VTP, Trunking, and VLAN Management

## لاب 14 — VTP والترنك وإدارة الـ VLANs

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 45 – 60 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

لو عندك عشر سويتشات، وعايز تعمل VLAN جديدة، هتعملها بإيدك على العشرة؟ الـ **VTP** بيحل المشكلة دي: بتعرّف الـ VLAN مرة واحدة على السويتش الرئيسي، والباقي بياخدها تلقائيًا.

اللاب ده بيوريك الأنماط التلاتة، وبيوريك ليه VTP سلاح ذو حدين.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
SW1 ══trunk══ SW2 ══trunk══ SW3
 │                          │
hosts                     hosts
```

___
<br>

# VTP Modes

## أنماط VTP

| Switch | Mode | Domain | VLANs |
|---|---|---|---|
| SW1 | **Server** | CCNA | 10, 20, 30 |
| SW2 | **Transparent** | CCNA | 40 |
| SW3 | **Client** | CCNA | مش قادر يعمل VLANs |

<div dir="rtl">

**Server**: بيعمل ويعدل الـ VLANs وبيبعت التحديثات.
**Client**: بيستقبل التحديثات، ومش قادر يعمل VLANs محلية.
**Transparent**: بيعدي التحديثات للغير، لكنه بيحتفظ بـ VLANs بتاعته لوحده.

</div>

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Trunks first**

```cisco
interface gigabitEthernet0/1
switchport mode trunk
switchport nonegotiate

interface gigabitEthernet0/2
switchport mode trunk
switchport nonegotiate
```

<div dir="rtl">

الـ `nonegotiate` بيقفل **DTP**، يعني المنفذ مش هيحاول يتفاوض على نوعه. القاعدة الأمنية: حدد نوع المنفذ بإيدك، ومتسيبش الجهاز يتفق لوحده.

</div>

**Step 2 — SW1 as server**

```cisco
vtp domain CCNA
vlan 10
name VLAN10
vlan 20
name VLAN20
vlan 30
name VLAN30
```

```cisco
show vtp status
show vlan brief
```

**Step 3 — SW2 as transparent**

```cisco
vtp mode transparent
vlan 40
name VLAN40
```

**Step 4 — SW3 as client**

```cisco
vtp mode client
vlan 50
```

```text
SW3 VLAN configuration not allowed when device is in CLIENT mode.
```

<div dir="rtl">

الرسالة دي مش خطأ في إعدادك، دي تأكيد إن النمط شغال. الـ Client بياخد بس.

</div>

**Step 5 — Access ports**

```cisco
interface range fastEthernet0/1 - 2
switchport mode access
switchport access vlan 10

interface fastEthernet0/3
switchport mode access
switchport access vlan 20
```

**Step 6 — Verify**

```cisco
show vlan brief
show interface fastEthernet0/1 switchport
```

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| VTP | بروتوكول نشر الـ VLANs بين السويتشات |
| VTP Domain | اسم النطاق، لازم يكون واحد على كل السويتشات |
| VTP Server | مصدر التعديلات |
| VTP Client | مستقبل بس |
| VTP Transparent | بيعدي التحديثات ويحتفظ بإعداداته |
| DTP | بروتوكول التفاوض على نوع المنفذ |
| Revision Number | رقم إصدار قاعدة الـ VLANs |

___
<br>

# Quick Review

## مراجعة سريعة

**What does VTP do?**
بينشر قاعدة الـ VLANs من السويتش الرئيسي لباقي السويتشات في نفس النطاق.

**Can a client switch create VLANs?**
لا، بيستقبل بس.

**What is the difference between transparent and client?**
الـ **Transparent** بيعدي التحديثات ويحتفظ بـ VLANs محلية، والـ **Client** بياخد من غيره.

**Why disable DTP on trunks?**
عشان تمنع أي جهاز غريب من التفاوض على نوع المنفذ، وده خطر أمني.

**What must match on all switches for VTP to work?**
اسم النطاق، ونوع الترنك، والاتصال ببعض.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تنسى النطاق.** كل سويتش بنطاق مختلف، ومفيش تحديثات بتوصل.

**2. ترفع رقم الإصدار بالغلط.** سويتش قديم برقم إصدار عالي ممكن يمسح قاعدة الـ VLANs من الشبكة كلها.

**3. تسيب DTP شغال.** أي حد يوصل كابل يقدر يتفاوض على ترنك.

**4. تفتكر إن VTP بيعمل كل حاجة.** هو بينشر الـ VLANs بس، مش بيخصص المنافذ ولا بيحط عناوين.

**5. تستخدم VTP في شبكة مش تحت سيطرتك.** ده أخطر استخدام، لأنه ممكن يمسح إعدادات.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **VTP shares the VLAN list, nothing else.**
>
> **VTP بينشر قائمة الـ VLANs وبس.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

تخيل عندك عشر سويتشات في مبنى. عايز تعمل VLAN جديدة للقسم الجديد. الحل الساذج إنك تقعد على كل سويتش تعمل الـ VLAN بإيدك. عشر مرات، وعشر فرص للغلط.

الـ VTP بيقول: خلّي سويتش واحد هو المرجع، والباقي ياخد منه. المرجع ده اسمه Server. اللي بياخد اسمه Client. واللي في النص، بيعدي التحديثات لكنه بيحتفظ بقائمة خاصة بيه، اسمه Transparent.

في اللاب ده: SW1 هو Server وعمل VLAN 10 و20 و30. SW2 في وضع Transparent وعمل VLAN 40 لوحده. SW3 في وضع Client، ولما حاولت تعمل VLAN 50 رفض، وقالك إن الجهاز في وضع Client.

طيب ليه VTP خطير؟ لأنه بيمسح ويعدل. لو دخل سويتش برقم إصدار أعلى، ممكن يمسح قاعدة الـ VLANs من الشبكة كلها. عشان كده في الشبكات الحقيقية الناس بتستخدم VTP بحذر، وساعات بتقفله وتشتغل بإيدها.

وحاجة مرتبطة: DTP. ده بروتوكول بيخلي المنافذ تتفاوض على نوعها لوحدها. مريح، بس خطر، لأن أي جهاز يوصلك كابل ممكن يطلب ترنك. عشان كده بنقفله بـ `switchport nonegotiate` وبنحدد النوع بإيدينا.

</div>

___
<br>

<div dir="rtl">

**المصدر:** اللاب ده متبني على Day 19 من ريبو https://github.com/TushanDorsey/Network-Engineering-Labs-CCNA-2026 ، واتعادت صياغته وشرحه بالعربي.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
