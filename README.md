# YUN Library

مكتبة واجهات لـ Roblox، مبنية على أسلوب Redz، وتشمل تأثيرات جاهزة: أيقونة خلفية، زر دوران حول القائمة، تأثيرات الخمول، وتبويبات تظهر كأيقونة فقط وتتمدد بالضغط المطول.

---

## فهرس

1. [التحميل](#1-التحميل)
2. [البداية السريعة](#2-البداية-السريعة)
3. [النافذة](#3-النافذة)
4. [التبويبات](#4-التبويبات)
5. [العناصر](#5-العناصر)
6. [نظام التأثيرات](#6-نظام-التأثيرات)
7. [الثيمات والمقياس](#7-الثيمات-والمقياس)
8. [الأيقونات](#8-الأيقونات)
9. [الحفظ (Flags)](#9-الحفظ-flags)
10. [صورة للمكتبة (AI prompt)](#10-صورة-للمكتبة-ai-prompt)

---

## 1. التحميل

ارفع ملف `YUN.lua` على رابط مباشر (GitHub Raw مثلاً) ثم استخدم:

```lua
local YUN = loadstring(game:HttpGet("https://raw.githubusercontent.com/aliazayduazaydu-cpu/YUN-library-/refs/heads/main/Library"))()
```

ملاحظة: الملف يرجع `YUN` في آخره، لذلك كل شي يبدأ من هذا المتغير.

---

## 2. البداية السريعة

```lua
local YUN = loadstring(game:HttpGet("https://raw.githubusercontent.com/aliazayduazaydu-cpu/YUN-library-/refs/heads/main/Library"))()

local Window = YUN:MakeWindow({
	Name = "My Hub",
	SubTitle = "by me",
	SaveFolder = "MyHub"
})

local Tab1 = Window:MakeTab({
	Title = "Main",
	Icon = "home"
})

Tab1:AddToggle({
	Name = "Toggle",
	Default = false,
	Callback = function(v)
		print("Toggle:", v)
	end
})
```

---

## 3. النافذة

### YUN:MakeWindow(Configs)

| المفتاح | الوصف | الافتراضي |
|---|---|---|
| `Name` | عنوان النافذة | `"YUN Library"` |
| `SubTitle` | النص الصغير بجانب العنوان | `"by : YUN"` |
| `SaveFolder` | اسم ملف الحفظ (يفعّل حفظ Flags) | `false` |
| `BackgroundIcon` | أيقونة خلفية (انظر قسم التأثيرات) | لا شي |
| `OrbitIcon` | أيقونة زر الدوران | أيقونة السنيك |
| `IdleDelay` | الثواني قبل تأثيرات الخمول | `20` |
| `Effects` | جدول إعدادات التأثيرات (انظر القسم 6) | الافتراضي |

### Window:AddMinimizeButton(Configs)

زر عائم يخفي ويظهر النافذة.

```lua
Window:AddMinimizeButton({
	Corner = { CornerRadius = UDim.new(0, 8) },
	Stroke = true,
	Button = { Image = "rbxassetid://10734924532" }
})
```

### Window:Dialog(Configs)

نافذة تأكيد.

```lua
Window:Dialog({
	Title = "Hello",
	Text = "This is a dialog",
	Options = {
		{ "Confirm", function() print("confirmed") end },
		{ "Cancel" }
	}
})
```

### Window:Set(title, subtitle)

يغير عنوان النافذة وعنوانها الفرعي.

```lua
Window:Set("New Title", "New subtitle")
```

### Window:Minimize()

يخفي ويظهر النافذة (نفس زر الدوران).

---

## 4. التبويبات

### Window:MakeTab(Configs)

| المفتاح | الوصف |
|---|---|
| `Title` | اسم التبويب |
| `Icon` | اسم أيقونة من `Icons` أو رابط `rbxassetid://` |

```lua
local Tab2 = Window:MakeTab({ Title = "Settings", Icon = "settings" })
```

### Tab:SetIconOnly(true / false)

يشغّل أو يوقف وضع "الأيقونة فقط" لتبويب معين. يعمل فقط إذا كان للتبويب أيقونة.

```lua
Tab2:SetIconOnly(false) -- يظهر الاسم دائماً
Tab2:SetIconOnly(true)  -- يرجع أيقونة فقط
```

### Tab:Enable() / Tab:Disable() / Tab:Visible(bool) / Tab:Destroy()

```lua
Tab2:Visible(false)
Tab2:Destroy()
```

### Window:SelectTab(رقم أو تبويب)

```lua
Window:SelectTab(1)
```

---

## 5. العناصر

كل عنصر يقبل مفاتيح بالاسم، أو أرقام بالترتيب (مثلاً `Configs[1]`).

### Tab:AddSection(Configs)

```lua
Tab1:AddSection({ Name = "Section Title" })
```

### Tab:AddParagraph(Configs)

```lua
Tab1:AddParagraph({
	Title = "Info",
	Text = "Some text here"
})
```

### Tab:AddButton(Configs)

| المفتاح | الوصف |
|---|---|
| `Name` | النص |
| `Desc` | وصف تحت النص |
| `Callback` | دالة تنفذ عند الضغط |

```lua
Tab1:AddButton({
	Name = "Click Me",
	Desc = "Prints a message",
	Callback = function()
		print("clicked")
	end
})
```

### Tab:AddToggle(Configs)

| المفتاح | الوصف |
|---|---|
| `Name` | النص |
| `Desc` | وصف |
| `Default` | القيمة الابتدائية (`true` / `false`) |
| `Flag` | اسم الحفظ (يحتاج `SaveFolder`) |
| `Callback` | تستقبل القيمة الجديدة |

```lua
Tab1:AddToggle({
	Name = "Auto Farm",
	Default = false,
	Flag = "AutoFarm",
	Callback = function(v)
		print("Auto Farm is", v)
	end
})
```

### Tab:AddDropdown(Configs)

| المفتاح | الوصف |
|---|---|
| `Name` | النص |
| `Options` | جدول الخيارات |
| `Default` | الخيار أو الخيارات الابتدائية |
| `MultiSelect` | `true` لاختيار أكثر من خيار |
| `Flag` | اسم الحفظ |
| `Callback` | تستقبل الاختيار |

```lua
Tab1:AddDropdown({
	Name = "Pick a fruit",
	Options = { "Apple", "Banana", "Orange" },
	Default = "Apple",
	MultiSelect = false,
	Callback = function(v)
		print("Selected:", v)
	end
})
```

### Tab:AddSlider(Configs)

| المفتاح | الوصف |
|---|---|
| `Name` | النص |
| `Min` | أقل قيمة (الافتراضي 10) |
| `Max` | أعلى قيمة (الافتراضي 100) |
| `Increase` | خطوة الزيادة (الافتراضي 1) |
| `Default` | القيمة الابتدائية (الافتراضي 25) |
| `Flag` | اسم الحفظ |
| `Callback` | تستقبل القيمة |

```lua
local Slider = Tab1:AddSlider({
	Name = "Walk Speed",
	Min = 16,
	Max = 200,
	Increase = 1,
	Default = 16,
	Flag = "WalkSpeed",
	Callback = function(v)
		game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = v
	end
})

Slider:Set(50) -- يغير القيمة من الكود
```

### Tab:AddTextBox(Configs)

| المفتاح | الوصف |
|---|---|
| `Name` | النص |
| `Default` | النص الابتدائي |
| `ClearText` | يمسح النص عند التركيز (`true` / `false`) |
| `PlaceholderText` | نص تلميح قبل الكتابة |
| `Callback` | تستقبل النص عند الخروج من الحقل |

```lua
Tab1:AddTextBox({
	Name = "Player Name",
	Default = "",
	PlaceholderText = "Type here",
	Callback = function(text)
		print("Typed:", text)
	end
})
```

### Tab:AddDiscordInvite(Configs)

```lua
Tab1:AddDiscordInvite({
	Name = "Our Discord",
	Desc = "Join for updates",
	Logo = "rbxassetid://YOUR_LOGO_ID",
	Invite = "https://discord.gg/YOUR_CODE"
})
```

العناصر كلها تدعم:

```lua
element:Visible(true)  -- يظهر أو يخفي العنصر
element:Destroy()      -- يحذف العنصر
```

---

## 6. نظام التأثيرات

كل التأثيرات تتحكم فيها من مكان واحد: جدول `Effects`. تقدر تغيّره وقت التشغيل بدون ما تلمس باقي الكود.

### الإعدادات الافتراضية

| المفتاح | الوصف | الافتراضي |
|---|---|---|
| `Enabled` | تشغيل أو إيقاف كل التأثيرات | `true` |
| `IconOnly` | التبويبات تظهر كأيقونة فقط | `true` |
| `TabHoldTime` | مدة الضغط المطول على التبويب (ثواني) | `0.35` |
| `OrbitSpeed` | سرعة دوران زر الدوران | `1.1` |
| `OrbitPad` | بُعد زر الدوران عن إطار القائمة (بكسل) | `16` |
| `IdleDelay` | الثواني قبل تأثيرات الخمول | `20` |
| `IdleTransparency` | شفافية القائمة وقت الخمول (0 واضحة، 1 مخفية) | `0.82` |

### طريقة 1: من النافذة مباشرة

```lua
Window:SetEffects({
	IdleDelay = 10,
	IdleTransparency = 0.9,
	TabHoldTime = 0.5,
	OrbitSpeed = 2,
	OrbitPad = 24,
	IconOnly = true,
	Enabled = true
})
```

### طريقة 2: من إعدادات النافذة

```lua
local Window = YUN:MakeWindow({
	Name = "My Hub",
	Effects = {
		IdleDelay = 15,
		TabHoldTime = 0.4
	}
})
```

### طريقة 3: إيقاف كل التأثيرات

```lua
Window:SetEffects({ Enabled = false })
```

### أيقونة الخلفية

```lua
Window:SetBackgroundIcon("rbxassetid://YOUR_ICON_ID", 0.88)
-- الرقم الثاني هو الشفافية (0.88 خفيفة جداً)
Window:SetBackgroundIcon({ "home", 0.9 }) -- أو باسم من Icons
```

### زر الدوران

```lua
Window:SetOrbitIcon("rbxassetid://YOUR_ICON_ID")
Window:SetOrbitIcon("settings")
```

الضغط على زر الدوران يخفي القائمة أو يظهرها.

### تأثيرات الخمول

بعد مدة `IdleDelay` بدون أي لمس أو حركة للماوس:

- القائمة تصبح شفافة.
- الأزرار والنصوص تبهت.
- الخلفية تتغير ألوانها تدريجياً.
- تظهر 3 نسخ شفافة من اسم القائمة بألوان تتغير، وتتحرك عشوائياً داخل القائمة فقط.

أي تفاعل يرجّع كل شي طبيعي بانتقال سلس.

```lua
Window:SetIdleDelay(30) -- 30 ثانية
```

### التبويبات: الضغط المطول

- الضغطة العادية تغيّر التبويب.
- الضغط المطول (حسب `TabHoldTime`) يوسّع الزر ويظهر الاسم الكامل مع الأيقونة.
- رفع الإصبع يرجعه أيقونة فقط.

---

## 7. الثيمات والمقياس

### الثيمات الجاهزة

```lua
YUN:SetTheme("Darker")
YUN:SetTheme("Dark")
YUN:SetTheme("Purple")
```

### تغيير الحجم

```lua
YUN:SetScale(1.1)
```

---

## 8. الأيقونات

```lua
local iconId = YUN:GetIcon("settings") -- يرجع rbxassetid://...
```

أي اسم من قائمة Lucide (بدون شرطات وبأحرف صغيرة) يشتغل، مثل `home`، `settings`، `user`، `arrowleft`.
ولو مررت رابط `rbxassetid://` مباشرة، يرجعه كما هو.

---

## 9. الحفظ (Flags)

إذا وضعت `SaveFolder` في `MakeWindow`، أي عنصر فيه `Flag` يحفظ قيمته في ملف JSON تلقائياً، ويرجع لها بعد إعادة التشغيل.

```lua
local Window = YUN:MakeWindow({
	Name = "My Hub",
	SaveFolder = "MyHub"
})

Tab1:AddToggle({
	Name = "Saved Toggle",
	Default = false,
	Flag = "SavedToggle",
	Callback = function(v) end
})
```

---

## 10. صورة للمكتبة (AI prompt)

انسخ هذا البرومت في أي أداة صور (Midjourney, DALL·E, Leonardo, Ideogram...):

```
A sleek futuristic UI library logo for a Roblox scripting library named "YUN",
dark charcoal background with soft gradient, glowing emerald and silver accents,
a minimal geometric "Y" shape formed by two glowing arcs merging into a single
stem with a small orbiting ring around it, subtle light particles, clean vector
style, modern tech aesthetic, centered composition, high contrast, 4k, crisp edges,
no text other than the letters "YUN" in a bold modern sans-serif font
```

نسخة أقصر لو تبي صورة خلفية بانر:

```
Wide banner, dark moody gradient background with emerald and silver light streaks,
floating translucent UI panels and glowing rotating orbit rings, futuristic
software interface aesthetic, minimal, cinematic lighting, 16:9, high detail
```
