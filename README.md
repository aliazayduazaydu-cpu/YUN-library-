# RedzLibrary ALAWI

مكتبة واجهات Roblox مبنية على Redz UI V5، مع إضافات ALAWI. هذا الملف يشرح كل ما تقدر المكتبة تسويه: النافذة، التبويبات، كل العناصر، الحفظ، الثيمات، والإضافات الجديدة.

> الحالة: الإضافات الجديدة (الخلفية، الأيقونة العائمة، وضع الخمول، التبويبات بأيقونة فقط) ما انجربت داخل Roblox بعد. جرّبها في مكان اختبار قبل الاستخدام.

## الملفات

| الملف | الوصف |
|---|---|
| `RedzLibrary_alawi.lua` | المكتبة كاملة مع الإضافات |
| `README.md` | هذا الملف |

## التحميل

ارفع `RedzLibrary_alawi.lua` على GitHub (Repository عام)، وخذ رابط Raw، ثم:

```lua
local redz = loadstring(game:HttpGet("https://raw.githubusercontent.com/aliazayduazaydu-cpu/YUN-library-/refs/heads/main/Library"))()
```

> `game:HttpGet` و`loadstring` و`writefile` و`readfile` و`setclipboard` تشتغل فقط في بيئات التنفيذ اللي تدعمها، مو في Roblox Studio العادي. المكتبة تتحقق من وجودها قبل الاستخدام، فما تنهار إذا غابت، بس بعض الميزات (الحفظ، النسخ) ما تشتغل.

---

## 1. الإعدادات العامة

### الثيمات

المكتبة فيها ثلاث ثيمات جاهزة: `Darker` و`Dark` و`Purple`.

```lua
redz:SetTheme("Purple")
```

الثيم يتغير على كل العناصر الموجودة مباشرة. الثيم المحفوظ يرجع تلقائياً عند التشغيل إذا كان الحفظ مفعّل.

### حجم الواجهة

```lua
redz:SetScale(1000) -- رقم بين 300 و 2000
```

### الأيقونات

تقدر تكتب اسم أيقونة من مجموعة Lucide (مثل `"home"` أو `"settings"`) أو تكتب `rbxassetid://` مباشرة:

```lua
local icon = redz:GetIcon("settings") -- يرجع rbxassetid://...
```

### الأحداث

المكتبة تطلق أحداث يقدر السكربت يستمع لها:

| الحدث | متى يشتغل |
|---|---|
| `FlagsChanged` | قيمة Flag تغيرت. يرجع `(Flag, Value)` |
| `ThemeChanged` | الثيم تغير. يرجع اسم الثيم |
| `ThemeChanging` | قبل تغيير الثيم |
| `FileSaved` | ملف الحفظ انكتب. يرجع `("Script-Flags", File, Encoded)` |
| `OptionAdded` | تمت إضافة خيار لقائمة Dropdown |

```lua
redz.Connection.FlagsChanged:Connect(function(flag, value)
	print(flag, value)
end)
```

الاتصال يقدر يتفصل:

```lua
local conn = redz.Connection.FlagsChanged:Connect(function() end)
conn:Disconnect()
```

---

## 2. إنشاء النافذة

```lua
local Window = redz:MakeWindow({
	Name = "ALAWI",              -- اسم النافذة (أو [1])
	SubTitle = "by : you",       -- نص صغير بجانب الاسم (أو [2])
	SaveFolder = "ALAWI.json",   -- ملف حفظ الـ Flags (أو [3]). false = بدون حفظ

	-- إضافات ALAWI
	IconTabs = true,
	BackgroundIcon = "rbxassetid://110574720115816",
	BackgroundTransparency = 0.85,
	IdleTime = 20,
})
```

| الخيار | الافتراضي | الوصف |
|---|---|---|
| `Name` / `Title` / `[1]` | `"redz Library V5"` | عنوان النافذة |
| `SubTitle` / `[2]` | `"by : redz9999"` | نص صغير بعد العنوان |
| `SaveFolder` / `[3]` | `false` | اسم ملف حفظ الـ Flags. يتطلب `writefile` و`readfile` |
| `IconTabs` | `false` | أزرار التبويب تكون أيقونة فقط، والضغط المطول يوسّعها |
| `BackgroundIcon` | `nil` | أيقونة تظهر خلف محتوى النافذة |
| `BackgroundTransparency` | `0.85` | شفافية أيقونة الخلفية |
| `IdleTime` | `20` | ثواني بدون تفاعل قبل دخول وضع الخمول |

النافذة فيها تحكم تلقائي: تقدر تسحبها من الشريط العلوي، وتغيّر حجمها من الزاوية السفلية اليمنى، وتغيّر عرض التبويبات من الخط الفاصل بينها وبين المحتوى. الحجم وعرض التبويبات يتحفظون تلقائياً إذا كان `writefile` متاح.

### أزرار الشريط العلوي

زر الإغلاق يفتح نافذة تأكيد. زر التصغير يصغّر النافذة لشريط صغير.

### دوال النافذة

```lua
Window:Set("اسم جديد", "نص فرعي")  -- يغيّر العنوان (أو Window:Set("اسم جديد") للعنوان فقط)
Window:Minimize()                  -- يخفي/يظهر النافذة كاملة
Window:MinimizeBtn()               -- يصغّر/يكبّر النافذة (نفس زر الشريط العلوي)
Window:CloseBtn()                  -- يفتح نافذة تأكيد الإغلاق
Window:SelectTab(1)                -- يفتح التبويب رقم 1
Window:SelectTab(Tab)              -- يفتح التبويب اللي رجعته من MakeTab
```

### زر عائم (يفتح/يخفي النافذة)

```lua
local FloatBtn = Window:AddMinimizeButton({
	Corner = { CornerRadius = UDim.new(0, 8) },
	Stroke = { Thickness = 1 },
	Button = { Image = "rbxassetid://110574720115816", Size = UDim2.fromOffset(40, 40) },
})
```

`AddMinimizeButton` يرجع `{Button, Corner, Stroke}`. الزر ينسحب بالماوس/اللمس، والضغطة تفتح أو تخفي النافذة.

### أيقونة عائمة (إضافة ALAWI)

```lua
Window:AddFloatingIcon({
	"rbxassetid://110574720115816",
	Size = 46,
	Spin = 140,
	Position = UDim2.fromOffset(20, 40),
	Callback = function()
		Window:Minimize()
	end,
})
```

| الخيار | الافتراضي | الوصف |
|---|---|---|
| `[1]` / `Icon` | — | الأيقونة (تقبل اسم Lucide أو `rbxassetid://`) |
| `Size` | `46` | حجم بالبكسل |
| `Spin` | `140` | سرعة الدوران بالدرجة في الثانية. `0` يوقفه |
| `Position` | `UDim2.fromScale(0.15, 0.15)` | موقع البداية |
| `Callback` | — | يشتغل عند الضغط (ما يشتغل إذا كان المستخدم سحب الأيقونة) |

الأيقونة تدور لكن زر الضغط ثابت معها، وتنسحب في أي مكان.

### خلفية النافذة (إضافة ALAWI)

```lua
Window:SetBackgroundIcon("rbxassetid://ASSET_ID", 0.9)
```

### وضع الخمول (إضافة ALAWI)

يشتغل تلقائياً بعد `IdleTime` ثانية بدون أي تفاعل:
- خلفية النافذة تصير أشفّ.
- الألوان تتدرج.
- اسم النافذة يتحرك عشوائياً داخل النافذة فقط.

أي حركة ماوس أو ضغطة ترجعها لوضعها الطبيعي. ما يأثر على الأزرار والعناصر.

### نافذة حوار (Dialog)

```lua
local Dialog = Window:Dialog({
	Title = "تأكيد",
	Text = "متأكد؟",
	Options = {
		{"تأكيد", function() print("confirmed") end},
		{"إلغاء"},
	},
})
```

الحوار يقفل تلقائياً بعد الضغط على أي زر. تقدر تضيف أزرار بعد الإنشاء:

```lua
Dialog:Button({"زر ثالث", function() print("third") end})
Dialog:Close()
```

---

## 3. التبويبات

```lua
local Main = Window:MakeTab({"Main", "home"})
-- أو
local Main = Window:MakeTab({Title = "Main", Icon = "home"})
```

| الخيار | الوصف |
|---|---|
| `[1]` / `Title` | اسم التبويب |
| `[2]` / `Icon` | أيقونة (اسم Lucide أو `rbxassetid://`) |

### دوال التبويب

```lua
Main:Enable()              -- يفتح التبويب
Main:Disable()             -- يقفل التبويب
Main:Visible(true)         -- يظهر/يخفي زر التبويب ومحتواه
Main:Destroy()             -- يحذف التبويب
```

### وضع التبويبات بأيقونة فقط (إضافة ALAWI)

مع `IconTabs = true` في `MakeWindow`:
- كل زر تبويب يظهر كأيقونة فقط بحجم 34 بكسل.
- ضغط مطول (0.4 ثانية) يوسّع الزر ويظهر اسم التبويب.
- رفع الإصبع يرجع الزر لحجمه الطبيعي.
- الضغطة العادية تفتح التبويب.

---

## 4. العناصر داخل التبويب

كل عنصر تقدر تمرر له جدول فيه مفاتيح بالاسم، أو قيم بالترتيب (`{ "اسم", ... }`). الأولوية للاسم إذا وُجد، وإلا للترتيب.

### Section (عنوان قسم)

```lua
local S = Main:AddSection("القسم الأول")
S:Set("اسم جديد")
S:Visible(false)    -- يخفي القسم
S:Destroy()
```

### Paragraph (فقرة نص)

```lua
local P = Main:AddParagraph({
	Title = "عنوان",
	Text = "نص الفقرة",
})
P:SetTitle("عنوان جديد")
P:SetDesc("نص جديد")
P:Set("عنوان", "نص")   -- أو Set("نص") لتغيير الوصف فقط
```

### Button (زر)

```lua
local B = Main:AddButton({
	Name = "تطبيق",
	Desc = "وصف اختياري",
	Callback = function()
		print("pressed")
	end,
})

B:Set("اسم جديد", "وصف جديد")
B:Set(function() print("new callback") end)  -- يغيّر الـ Callback
B:Callback(function() print("another") end)  -- يضيف Callback ثاني
B:Visible(false)
B:Destroy()
```

| المفتاح | الافتراضي | الوصف |
|---|---|---|
| `Name` / `[1]` | `"Button!"` | الاسم |
| `Desc` / `Description` | `""` | وصف |
| `Callback` / `[2]` | — | الدالة اللي تشتغل عند الضغط |

### Toggle (مفتاح تشغيل/إيقاف)

```lua
local T = Main:AddToggle({
	Name = "Auto Farm",
	Desc = "وصف",
	Default = false,
	Flag = "AutoFarm",  -- يحفظ القيمة في ملف الحفظ
	Callback = function(state)
		print("Auto Farm:", state)
	end,
})

T:Set(true)          -- يغيّر الحالة ويستدعي الـ Callback
T:Set(false, true)   -- يغيّر الحالة بدون استدعاء الـ Callback
T:Set("اسم جديد")
T:Set("اسم", "وصف")
T:Set(function() end) -- يغيّر الـ Callback
```

| المفتاح | الافتراضي | الوصف |
|---|---|---|
| `Name` / `[1]` | `"Toggle"` | الاسم |
| `Desc` | `""` | وصف |
| `Default` / `[2]` | `false` | الحالة الأولية |
| `Callback` / `[3]` | — | يستدعى بقيمة الحالة الجديدة |
| `Flag` / `[4]` | `false` | اسم Flag للحفظ |

### Dropdown (قائمة منسدلة)

```lua
local D = Main:AddDropdown({
	Name = "اختر",
	Desc = "وصف",
	Options = {"A", "B", "C"},
	Default = "A",         -- أو جدول لـ MultiSelect
	MultiSelect = false,
	Flag = "ChosenOption",
	Callback = function(selected)
		print(selected)
	end,
})

D:Add("D", "E")          -- يضيف خيارات (انظر ملاحظة الأخطاء أدناه)
D:Remove(1)              -- يحذف خيار بالرقم
D:Select("B")            -- يختار خيار بالاسم أو الرقم
D:Set({"X", "Y"}, true)  -- يستبدل كل الخيارات. الوسيط الثاني true يمسح القديم
D:Callback(function() end)
D:Visible(false)
D:Destroy()
```

| المفتاح | الافتراضي | الوصف |
|---|---|---|
| `Name` / `[1]` | `"Dropdown"` | الاسم |
| `Options` / `[2]` | `{}` | قائمة الخيارات |
| `Default` / `[3]` | `{}` | الخيار المختار أولاً |
| `Callback` / `[4]` | — | يستدعى بالخيار المختار |
| `Flag` / `[5]` | `false` | اسم Flag للحفظ |
| `MultiSelect` | `false` | يسمح باختيار أكثر من خيار |

مع `MultiSelect = true` الـ Callback يرجع جدول فيه `{اسم = true/false}`. الزر يعرض الخيارات المختارة مفصولة بفاصلة.

### Slider (منزلق رقمي)

```lua
local SL = Main:AddSlider({
	Name = "السرعة",
	Desc = "وصف",
	Min = 10,
	Max = 100,
	Increase = 1,     -- الخطوة
	Default = 25,
	Flag = "Speed",
	Callback = function(value)
		print(value)
	end,
})

SL:Set(50)           -- يغيّر القيمة
SL:Set("اسم جديد")
SL:Set(function() end)
SL:Callback(...)
SL:Visible(false)
SL:Destroy()
```

| المفتاح | الافتراضي | الوصف |
|---|---|---|
| `Name` / `[1]` | `"Slider!"` | الاسم |
| `Min` / `[2]` | `10` | أقل قيمة |
| `Max` / `[3]` | `100` | أعلى قيمة |
| `Increase` / `[4]` | `1` | الخطوة |
| `Default` / `[5]` | `25` | القيمة الأولية |
| `Callback` / `[6]` | — | يستدعى بالقيمة |
| `Flag` / `[7]` | `false` | اسم Flag للحفظ |

### TextBox (حقل نص)

```lua
local TB = Main:AddTextBox({
	Name = "الاسم",
	Default = "",
	ClearText = false,         -- يمسح النص عند التركيز عليه
	PlaceholderText = "اكتب هنا",
	Callback = function(text)
		print(text)
	end,
})

TB.OnChanging = function(text)
	return text:upper()   -- تعديل النص قبل الإرسال (اختياري)
end

TB:Visible(false)
TB:Destroy()
```

| المفتاح | الافتراضي | الوصف |
|---|---|---|
| `Name` / `[1]` | `"Text Box"` | الاسم |
| `Default` / `[2]` | `""` | النص الأولي |
| `ClearText` / `[3]` | `false` | يمسح النص عند التركيز |
| `Callback` / `[4]` | — | يستدعى بالنص عند الانتهاء من الكتابة |
| `PlaceholderText` / `[5]` | `"Input"` | النص الظاهر عند الفراغ |

### Discord Invite (زر انضمام لسيرفر)

```lua
Main:AddDiscordInvite({
	Title = "سيرفر الدعم",
	Desc = "انضم لنا",
	Logo = "rbxassetid://ASSET_ID",
	Invite = "https://discord.gg/XXXX",
})
```

الزر ينسخ الرابط للحافظة، ويتغير لنص "Copied to Clipboard" لمدة 5 ثواني. يحتاج `setclipboard`.

---

## 5. الحفظ (Flags)

إذا حطيت `SaveFolder` في `MakeWindow` (مثلاً `"ALAWI.json"`)، كل عنصر فيه `Flag` يحفظ قيمته تلقائياً في الملف:

- Toggle: يحفظ `true/false`.
- Slider: يحفظ الرقم.
- Dropdown: يحفظ الاختيار (أو الجدول في MultiSelect).

عند التشغيل التالي، المكتبة تقرا الملف وتطبق القيم على العناصر اللي لها نفس الـ Flag. الحفظ يحتاج `writefile` و`readfile` و`isfile`.

```lua
redz.Connection.FileSaved:Connect(function(kind, file, encoded)
	print("Saved", file)
end)
```

---

## 6. ملاحظات مهمة

- **الإضافات الجديدة**: `IconTabs` و`AddFloatingIcon` و`SetBackgroundIcon` و`BackgroundIcon` و`IdleTime` مبنية على الدوال الداخلية للمكتبة (`CreateTween` و`MakeDrag` و`Create`)، فإذا غيّرتها الإضافات بتتأثر.
- **ما انجربت داخل Roblox**: الإضافات الجديدة كتبت بدون اختبار. جرّبها في مكان اختبار.
- **أيقونات `rbxassetid://`** لازم تكون صالحة. أيقونات Lucide بالاسم تعمل فقط إذا كان الاسم موجود في القائمة.

### أخطاء معروفة في الكود الأصلي

- `Dropdown:Add(...)` إذا مررت جدول يستخدم متغير `Option` غير معرّف، فيطلع خطأ. الحل: مرر الخيارات مباشرة بدل الجدول، مثل `D:Add("X", "Y")`.
- `Dropdown:Remove(Option)` فيه شرط غير واضح يحذف أكثر من خيار إذا كان الاسم `"Option"`. تجنب استخدامها بالاسم.
- المكتبة تستخدم `table.foreach` في أماكن كثيرة، وهي دالة قديمة ممكن ما تكون مدعومة في بعض البيئات الحديثة.
