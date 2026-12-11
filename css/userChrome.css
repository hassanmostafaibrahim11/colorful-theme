/*@import url("bar-theme.css");*/
/*@import "user.css";*/

/*   side view */
#urlbar .urlbar-page-action[id*="side-view"] .urlbar-icon {
  list-style-image: none !important;
  background-color: currentColor !important;
  -webkit-mask: url("side-view.svg") center / contain no-repeat !important;
          mask: url("side-view.svg") center / contain no-repeat !important;
  filter: none !important; /* تعطيل فلتر الوضع الداكن بتاع فايرفوكس */
}



/* ========== readinglist → Toolbar ========== */
#nav-bar toolbarbutton[id*="readinglist"] .toolbarbutton-icon,
#nav-bar toolbarbutton[data-extensionid*="readinglist"] .toolbarbutton-icon {
  list-style-image: none !important;
  background-color: currentColor !important;
  -webkit-mask: var(--webextension-toolbar-image) center / contain no-repeat !important;
          mask: var(--webextension-toolbar-image) center / contain no-repeat !important;
}

/* ========== firefoxpwa → URL bar ========== */
/* --webextension-urlbar-image و --pageAction-image-16px مش موجودين في فايرفوكس الحديث،
   فالـ mask كان بيبقى فاضي والخلفية كانت بتظهر كمربع. بنستخدم ملف الشكل الأصلي مباشرة. */
#urlbar .urlbar-page-action[id*="firefoxpwa"] .urlbar-icon {
  list-style-image: none !important;
  background-color: currentColor !important;
  -webkit-mask: url("pwa-install-mono.svg") center / contain no-repeat !important;
          mask: url("pwa-install-mono.svg") center / contain no-repeat !important;
  filter: none !important; /* تعطيل فلتر الوضع الداكن بتاع فايرفوكس */
}


/* ==========================================================
   ألوان التدرج المركزية: غيّر من هنا بس
   (غامقة وهادية، ومقبولة على الثيم الفاتح كمان)
   ========================================================== */
:root {
  --c1: 38, 26, 66;      /* بنفسجي غامق */
  --c2: 74, 30, 48;      /* أحمر غامق */
  --c3: 18, 52, 62;      /* تيل غامق */

  --a-tab: 0.20;         /* شفافية التاب النشط (أقل = أشفّ) */
  --a-bar: 0.70;         /* شفافية شريط العنوان وقائمته */
  --a-panel: var(--a-bar);   /* القوائم والـ panels: نفس شفافية الشريط وقائمته بالظبط (الفاتح بيستخدم --a-light) */
  --a-menu: 0;          /* طبقة اللون الأساسي تحت تدرج القوائم: 0 = من غير طبقة، التدرج بس زي قائمة الـ url */

  /* حدود القوائم والـ panels (القائمة اليمين): مشتقة من لون خلفيتها بدرجة أغمق.
     دي قيمة احتياطية، والقيمة الفعلية بتتحدد في بلوك الفاتح وبلوك الداكن في آخر الملف. */
  --menu-border: rgba(var(--c2), 0.60);

  /* التدرج القديم*/
  --tab-grad: linear-gradient(90deg, 
    rgba(var(--c1), var(--a-tab)),
    rgba(var(--c2), var(--a-tab)),
    rgba(var(--c3), var(--a-tab)));

  --bar-grad: linear-gradient(90deg,
    rgba(var(--c1), var(--a-bar)),
    rgba(var(--c2), var(--a-bar)),
    rgba(var(--c3), var(--a-bar)));

  --panel-grad: linear-gradient(90deg,
    rgba(var(--c1), var(--a-panel)),
    rgba(var(--c2), var(--a-panel)),
    rgba(var(--c3), var(--a-panel)));

  --glass-grad: var(--bar-grad);
  --ug: linear-gradient(to right, #9f1aff, #8a46ff, #5d7dff, #1c99ff, #00ddff);
}


/* ==========================================================
   Tab colors: magenta -> orange -> lime -> cyan (repeating)
   Tab shape / border-radius is NOT touched.
   ========================================================== */
#tabbrowser-tabs .tabbrowser-tab:nth-child(4n+1) { --tab-c: 224, 72, 168; }   /* magenta */
#tabbrowser-tabs .tabbrowser-tab:nth-child(4n+2) { --tab-c: 140, 210, 50; }   /* lime*/
#tabbrowser-tabs .tabbrowser-tab:nth-child(4n+3) { --tab-c: 232, 164, 90; }   /* orange */
#tabbrowser-tabs .tabbrowser-tab:nth-child(4n+4) { --tab-c: 63, 216, 232; }   /* cyan */



/* Soft background from the same color */
#tabbrowser-tabs .tab-background {
  background-color: rgba(var(--tab-c), 0.10) !important;
}

/* Tab text and close button */
#tabbrowser-tabs .tab-label,
#tabbrowser-tabs .tab-close-button {
  color: rgb(var(--tab-c)) !important;
  fill: rgb(var(--tab-c)) !important;
}

/* Selected tab: غامق في الداكن، فاتح جداً في الفاتح */
:root {
  --sel-tab-grad: var(--bar-grad);
  --sel-tab-base: rgba(8, 10, 22, 0.80);
  --sel-tab-fg: #e8f8ff;
}

#tabbrowser-tabs .tabbrowser-tab[selected] .tab-background {
  background: var(--sel-tab-grad), var(--sel-tab-base) !important;
}
#tabbrowser-tabs .tabbrowser-tab[selected] .tab-label,
#tabbrowser-tabs .tabbrowser-tab[selected] .tab-close-button {
  color: var(--sel-tab-fg) !important;
  fill: var(--sel-tab-fg) !important;
}

/* ---------- URL bar ---------- */
:root {
  --bar-base: rgba(8, 10, 22, 0.80);
  --bar-border: rgba(63, 216, 232, 0.30);
}

#urlbar-background {
  background: var(--bar-grad), var(--bar-base) !important;
  border: 1px solid var(--bar-border) !important;
  box-shadow: none !important;
}
#urlbar[focused] #urlbar-background,
#urlbar[open] #urlbar-background {
  background: var(--bar-grad), var(--bar-base) !important;
}
.urlbarView { background: transparent !important; }

/* ---------- Right menu + panels ---------- */
panel,
#appMenu-popup {
  --arrowpanel-background: rgba(10, 12, 26, var(--a-menu)) !important;
  --panel-background: rgba(10, 12, 26, var(--a-menu)) !important;
  --arrowpanel-border-color: var(--menu-border) !important;
  --panel-border-color: var(--menu-border) !important;
}
.panel-arrowcontent {
  background-image: var(--panel-grad) !important;
}


/* ---------- القوائم + قائمة اليمين (Nova) ---------- */
:root,
menupopup,
panel,
panelview {
  --arrowpanel-background: rgba(10, 12, 26, var(--a-menu)) !important;
  --panel-background: rgba(10, 12, 26, var(--a-menu)) !important;
  --menu-background-color: rgba(10, 12, 26, var(--a-menu)) !important;
  --arrowpanel-border-color: var(--menu-border) !important;
  --panel-border-color: var(--menu-border) !important;
}

panelview,
.panel-arrowcontent {
  background-image: var(--panel-grad) !important;
}


/* ---------- الشريط ---------- */

/* الشريط والقائمة: زجاج بنفس التدرج */
.urlbar-background,
#urlbar[open] #urlbar-results {
  background: var(--bar-grad) !important;
  border: none !important;
  box-shadow: none !important;
}

/* كل اللي جوه القائمة شفاف
   (الصفوف .urlbarView-row مش هنا عن قصد: الصف المحدد بالسهم أو تحت الماوس
   ياخد خلفية ثيم فايرفوكس الافتراضية من غير أي تعديل مننا) */
#urlbar[open] .urlbarView,
#urlbar[open] .urlbarView-body-outer,
#urlbar[open] .urlbarView-body-inner,
#urlbar[open] .urlbarView-results,
#urlbar[open] .urlbar-input-container {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

/* نفس العرض + تغطية الفراغ */

#urlbar[open] #urlbar-results {
  margin-inline: -4px -4px !important;
  margin-top: -7px !important;
  padding-top: 7px !important;
  margin-bottom: -5px !important;
  border-radius: 0 0 25px 25px !important;
  overflow: hidden !important;
}
#urlbar[open] .urlbar-background::after {
  content: "";
  position: absolute;
  left: 0; right: 0; top: 100%;
  height: 8px;
  background-image: var(--glass-grad);
  pointer-events: none;
}

/* الإطار المتدرج حوالين الصندوق كله */
#urlbar[open]::before {
  content: "";
  position: absolute;
  inset: 0;
  padding: 0px;
  border-radius: 0px;
  background: var(--ug);
  mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
  mask-composite: exclude;
  pointer-events: none;
}

#urlbar[focused] > .urlbar-background,
#urlbar[focused] .urlbar-input-container,
#urlbar[open] .urlbar-input-container {
  outline: none !important;
  box-shadow: none !important;
  border-color: transparent !important;
}

/* (اتشالت إزاحة translate: كانت بتنزّل الشريط لتحت لما يتفتح) */

/* كل القوائم والـ panels: الخلفية بتتحط من المتغيرات المركزية (شفافة بنفس القيمة في الوضعين).
   ::part(content) هو الجزء اللي فايرفوكس بيرسم عليه خلفية الـ panel والقائمة. */
panel::part(content),
menupopup::part(content) {
  background-color: var(--panel-background, var(--arrowpanel-background)) !important;
}

/* panels من غير panelview (زي قائمة الـ chatbot) */
panel:not(:has(panelview))::part(content) {
  background-image: var(--panel-grad) !important;
}


/* ===== حدود التاب النشط + حدود الـ pill =====
   الدارك: تدرج فاتح (نسخة أفتح من تدرج الشريط بنفسجي ← أحمر ← تيل)
   الفاتح: تدرج غامق (نسخة أغمق من تدرج خلفية التاب، معرّف في بلوك الفاتح تحت) ===== */
:root {
  /* --sel-border-width معرّف هنا عشان الحدود تظهر في الدارك كمان
     (لو معرّف في بلوك الفاتح بس، الـ padding بيبقى صفر وما بتتعرضش) */
  --sel-border-width: 1px;

  /* نفس ألوان الشريط (--c1/--c2/--c3) بس أفتح عشان تبان على الغامق */
  --b1: 131, 104, 204;   /* بنفسجي */
  --b2: 197, 94, 136;    /* أحمر/وردي */
  --b3: 63, 167, 184;    /* تيل */

  --sel-border-grad: linear-gradient(90deg,
    rgb(var(--b1)),
    rgb(var(--b2)),
    rgb(var(--b3)));
}

/* خلفية التاب النشط: لكل التابات (عادي و container) */
#tabbrowser-tabs .tabbrowser-tab[selected] .tab-background {
  background: var(--sel-tab-grad), var(--sel-tab-base) !important;
}

/* التاب النشط العادي: شيل حد فايرفوكس الافتراضي (outline / shadow / border) عشان تفضل
   طبقة الحدود المتدرجة بتاعتنا بس. بتطبق على الدارك والفاتح.

   border: 0  (بدل border-color: transparent):
   تاب فايرفوكس عليه حد شفاف 1px، وطبقة الحدود المتدرجة (::after) بتتحط جوّه الحد ده،
   فكانت بتتحسب بكسل جوه من كل ناحية، والتاب النشط بيبان أقصر من العادي.
   شيل الحد بيخلي الحدود المتدرجة على الحافة الخارجية بالظبط، زي التابات العادية. */
#tabbrowser-tabs .tabbrowser-tab[selected]:not([usercontextid]) .tab-background {
  position: relative !important;
  outline: none !important;
  box-shadow: none !important;
  border: 0 !important;
}

/* الحدود المتدرجة: للتابات العادية فقط، تابات الـ container تتصرف طبيعي */
#tabbrowser-tabs .tabbrowser-tab[selected]:not([usercontextid]) .tab-background::after {
  content: "";
  position: absolute;
  inset: 0;
  padding: var(--sel-border-width);
  border-radius: inherit;
  background: var(--sel-border-grad);
  -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
  -webkit-mask-composite: xor;
          mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
          mask-composite: exclude;
  pointer-events: none;
}


/* ==========================================================
   الوضع الفاتح (آخر الملف عشان يغلب أي حاجة قبله)
   غيّر الألوان من هنا بس
   ========================================================== */
@media (prefers-color-scheme: light) {
  :root {
    /* التدرج الفاتح: برتقالي ← ماجنتا ← سماوي */
    --l1: 252, 224, 245;   /* ماجنتا */
    --l2: 226, 243, 203;     /*ليموني*/
    --l3: 255, 232, 214;   /* برتقالي */
    --l4: 214, 248, 255;   /* سماوي */
    /* نفس التدرج بس أغمق (حدود التاب النشط) */
    --d1: 185, 82, 18;     /* برتقالي غامق */
    --d2: 112, 62, 190;    /* بنفسجي غامق */
    --d3: 0, 118, 142;     /* سماوي غامق */
    
    --a-light: 0.5;       /* شفافية كل التدرجات */

    --sel-tab-grad: linear-gradient(90deg,
      rgba(var(--l1), var(--a-light)),
      /*rgba(var(--l2), var(--a-light)),*/
      rgba(var(--l3), var(--a-light)),
      rgba(var(--l4), var(--a-light)));
    --bar-grad: var(--sel-tab-grad);
    --glass-grad: var(--sel-tab-grad);
    --panel-grad: var(--sel-tab-grad);
    --tab-grad: var(--sel-tab-grad);

    --sel-tab-base: rgba(255, 255, 255, 0.85);
    --bar-base: rgba(255, 255, 255, 0.10);   /* طبقة بيضا خفيفة تحت التدرج: زوّدها لو عايزه أقل شفافية */
    --bar-border: rgba(214, 70, 170, 0.35);
    --sel-tab-fg: #1c1b22;

    /* حدود التاب النشط في الفاتح: نفس تدرج خلفية التاب بس أغمق (التابات العادية بس، الكونتينر زي ما هو) */
    --sel-border-width: 1px;
    --sel-border-grad: linear-gradient(90deg,
      rgb(var(--d1)),
      rgb(var(--d2)),
      rgb(var(--d3)));
  }

  /* شفافية القوائم: بتتحكم فيها --a-menu (نفسها في الدارك والفاتح) */
  :root,
  menupopup,
  panel,
  panelview {
    --arrowpanel-background: rgba(250, 250, 253, var(--a-menu)) !important;
    --panel-background: rgba(250, 250, 253, var(--a-menu)) !important;
    --menu-background-color: rgba(250, 250, 253, var(--a-menu)) !important;
    --arrowpanel-color: #1c1b22 !important;
    --panel-color: #1c1b22 !important;
    --menu-color: #1c1b22 !important;
    --arrowpanel-border-color: var(--menu-border) !important;
    --panel-border-color: var(--menu-border) !important;
  }

  #appMenu-popup {
    --arrowpanel-background: rgba(250, 250, 253, var(--a-menu)) !important;
    --panel-background: rgba(250, 250, 253, var(--a-menu)) !important;
    --arrowpanel-color: #1c1b22 !important;
    --panel-color: #1c1b22 !important;
    --arrowpanel-border-color: var(--menu-border) !important;
    --panel-border-color: var(--menu-border) !important;
  }

  /* القائمة اللي بتنزل في الفاتح: طبقة التدرج الوحيدة اللي بترسم خلفية القائمة (75% من --theme-alpha).
     الطبقات التانية (#urlbarView-background) شفافة تحت عشان ما يتراكبش تدرج فوق تدرج. */
  #urlbar[open] #urlbar-results {
    background: var(--bar-grad) !important;
  }

  /* سبب عدم الشفافية: قيمة الـ panel الأبيض (0.94) كانت بتتوارث للشريط وقائمته.
     بنقطعها على الشريط نفسه، وبنشيل أي لون خلفية معتم من الطبقات اللي جواه. */
  #urlbar {
    --arrowpanel-background: transparent !important;
    --panel-background: transparent !important;
    --menu-background-color: transparent !important;
    --urlbar-box-bgcolor: transparent !important;
    --urlbar-box-focus-bgcolor: transparent !important;
    --toolbar-field-focus-background-color: transparent !important;
  }
  #urlbar[open] .urlbarView,
  #urlbar[open] .urlbarView-body-outer,
  #urlbar[open] .urlbarView-body-inner,
  #urlbar[open] .urlbarView-results,
  #urlbar[open] #urlbarView-background,
  #urlbar[open] .urlbarView-background {
    background: transparent !important;
    backdrop-filter: none !important;
  }
}


/* ==========================================================
   شريط العنوان عند الفتح: نفس الارتفاع ونفس المكان (زي الصورة)
   حدود متدرجة غامقة بدل البرتقالي، والقائمة تحته
   ========================================================== */
#urlbar {
  /*--focus-outline-color: transparent !important;*/
  --urlbar-border-w: 0.9px;
}

/* ثبّت صف الكتابة: ما يكبرش ولا الكلام ينزل لتحت لما يتمدد الشريط */
#urlbar[breakout-extend] > .urlbar-input-container {
  height: var(--urlbar-height) !important;
  min-height: 0 !important;
  padding-block: 0 !important;
  align-items: center !important;
}

/* شيل البرتقالي والحدود الافتراضية */
#urlbar[focused] > #urlbar-background,
#urlbar[focused] > .urlbar-background,
#urlbar[open] > #urlbar-background,
#urlbar[open] > .urlbar-background {
  outline: none !important;
  box-shadow: none !important;
  border-color: transparent !important;
}

/* الحدود المتدرجة: حوالين صف الكتابة بس (الـ pill) مش حوالين الكارت كله */
#urlbar[open] .urlbar-input-container {
  position: relative;
}

/* بتظهر بس لما القائمة مفتوحة. [focused] اتشال لأن فايرفوكس بيسيبه
   على الشريط لما ترجع من نافذة تانية، فكان الخط بيفضل من غير قائمة. */
#urlbar[open] .urlbar-input-container::before {
  content: "";
  position: absolute;
  inset-block: 0;
  inset-block-end: 0.4px;      /* توازن المسافة فوق وتحت الكبسولة */
  inset-inline-start: 5px;     /* بعد الحدود عن حافة الكارت من الشمال */
  inset-inline-end: 2px;       /* ومن اليمين */
  padding: var(--urlbar-border-w);
  border-radius: 999px;
  border-top-left-radius: 999px;      /* الطرفين دايرة كاملة عشان تمشي مع شكل الكبسولة */
  border-bottom-left-radius: 999px;
  border-top-right-radius: 999px;
  border-bottom-right-radius: 999px;
  background: var(--sel-border-grad);
  -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
  -webkit-mask-composite: xor;
          mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
          mask-composite: exclude;
  pointer-events: none;
  z-index: 1;
}

/* شيل أي خط فاصل بين صف الكتابة والقائمة */
#urlbar[open] .urlbarView,
#urlbar[open] .urlbarView-body-outer,
#urlbar[open] #urlbar-results {
  border-top: none !important;
}


/* ==========================================================
   ثبّت مكان الشريط: ما يطلعش لفوق ولا يكبر لما تدوس عليه
   (القائمة بس هي اللي بتنزل تحته)
   ========================================================== */

/* قص الجزء الزايد من أعلى الكارت: الكارت كان بادئ حوالي 8px فوق مكان الشريط المقفول.
   --card-top-cut هو المسافة اللي بتتقص من فوق. زوّده عشان الكارت ينزل أكتر، وقلّله عشان يطلع. */
#urlbar[open] {
  --card-top-cut: 4px;
}
#urlbar[open] > .urlbar-background {
  clip-path: inset(var(--card-top-cut) -2px -12px -2px round 20px 20px 0 0) !important;
}

#urlbar[breakout][breakout-extend] > .urlbar-background {
  inset-block-start: 14px !important;   /* القيمة الأصلية عندك */
  margin-top: 0 !important;
}


/* ظبط محتوى القائمة: رجّعه 4px للداخل عشان يتماشى مع الصورة (الـ margin السالب كان بيزحزحه) */
#urlbar[open] #urlbar-results {
  /* padding-inline: -10px !important;*/
}


/* كبسولة Firefox ومؤشر البحث زي ما هم */
#urlbar[open] #identity-box,
#urlbar[open] #urlbar-search-mode-indicator {
  margin-inline-start: 2px !important;
}


/* كبسولة جوجل: تبقى بنفس بُعد كبسولة Firefox عن الحد الشمال.
   كبسولة جوجل بتظهر لما الشريط يكون في حالة كتابة (pageproxystate="invalid")
   وكبسولة Firefox لما يكون فيه صفحة محمّلة (valid). القاعدة دي بتبعّد الحد الشمال
   عن الكبسولة من غير ما تعتمد على اسم عنصر. زوّد الفرق (قلّل الرقم) لو عايزها أبعد. */
#urlbar[open][pageproxystate="invalid"] .urlbar-input-container::before {
  margin-inline-start: -4px;   /* كانت 5px */
}


/* ==========================================================
   حقل البحث في صفحة الإضافات/الثيمات (about:addons): حلقة التركيز شفافة
   (الحد الأصلي بتاع الحقل بيفضل، بس الحلقة السميكة اللي فوقه بتختفي)
   ========================================================== */
@-moz-document url-prefix("about:addons") {
  :root {
    --focus-outline-color: transparent !important;
  }
  :focus-visible {
    outline-color: transparent !important;
  }
}


/* ==========================================================
   القوائم والـ panels: من غير أي خلفية تحتها (دارك وفاتح)
   كل الطبقات اللي ممكن ترسم لون تحت القوائم بتتحط شفافة،
   وبيفضل بس طبقة التدرج الواحدة (بشفافية --a-panel / --a-light = 0.40).
   ========================================================== */
panel,
panel::part(content),
panelmultiview,
.panel-viewcontainer,
.panel-viewstack,
panelview,
.panel-subview-body,
.panel-arrowcontent,
menupopup,
menupopup::part(content) {
  background-color: transparent !important;
}

/* القوائم العادية (menupopup) تاخد نفس التدرج الواحد */
menupopup::part(content) {
  background-image: var(--panel-grad) !important;
  background-color: transparent !important;
  } 
/** لو شيلته هيلون بكذا لون للتاب النشط*/
  


/* ==========================================================
   اللي طلع من فحص Browser Toolbox (قيم حقيقية مش تخمين):
   - #urlbarView-background كان rgb(255,255,255) = الطبقة البيضا المعتمة تحت نتايج قائمة الشريط
   - <panel-list> (قائمة محرك البحث وقائمة "..." بتاعت النتيجة) كانت rgb(255,255,255)
   ========================================================== */
#urlbarView-background,
.urlbarView-background {
  background: var(--bar-grad) !important;
}

panel-list {
  background-color: transparent !important;
}


/* ==========================================================
   التاب النشط: نفس لون التاب وهو غير نشط، بس أفتح
   - الخلفية: نفس لون التاب بنفس الشفافية الثابتة (0.10) بس أفتح
   - الكتابة وزرار الإغلاق: نفس لون التاب بس أفتح
   - الحدود: نفس لون التاب بس أفتح (التابات العادية بس، الكونتينر زي ما هو)
   لو عايز ترجع للشكل القديم: امسح البلوك ده كله.
   ========================================================== */
:root {
  --tab-lift: white;        /* اللون اللي بنفتّح بيه. في الفاتح جرّب black عشان النشط يبان أغمق وأوضح */
}

/* الخلفية */
#tabbrowser-tabs .tabbrowser-tab[selected] .tab-background {
  background: color-mix(in srgb,
    color-mix(in srgb, rgb(var(--tab-c)) 72%, var(--tab-lift)),   /* 72% = لون التاب، الباقي تفتيح */
    transparent 90%) !important;                                   /* 90% شفاف = نفس شفافية 0.10 */
}

/* الكتابة وزرار الإغلاق */
#tabbrowser-tabs .tabbrowser-tab[selected] .tab-label,
#tabbrowser-tabs .tabbrowser-tab[selected] .tab-close-button {
  color: color-mix(in srgb, rgb(var(--tab-c)) 70%, var(--tab-lift)) !important;
  fill: color-mix(in srgb, rgb(var(--tab-c)) 70%, var(--tab-lift)) !important;
}

/* الحدود (سُمكها لسه من --sel-border-width) */
#tabbrowser-tabs .tabbrowser-tab[selected]:not([usercontextid]) .tab-background::after {
  background: color-mix(in srgb, rgb(var(--tab-c)) 70%, var(--tab-lift)) !important;
}



/* جعل الحاوية الداخلية للقائمة شفافة */

/* ==========================================================
   التاب النشط في الفاتح: كتابة وحدود بدرجات غامقة من نفس لون التاب
   ========================================================== */
@media (prefers-color-scheme: light) {
  #tabbrowser-tabs .tabbrowser-tab:nth-child(4n+1) { --tab-fg-sel: 176, 30, 124; }   /* ماجنتا */
  #tabbrowser-tabs .tabbrowser-tab:nth-child(4n+2) { --tab-fg-sel: 72, 120, 10; }    /* ليموني */
  #tabbrowser-tabs .tabbrowser-tab:nth-child(4n+3) { --tab-fg-sel: 176, 92, 20; }    /* برتقالي */
  #tabbrowser-tabs .tabbrowser-tab:nth-child(4n+4) { --tab-fg-sel: 0, 120, 140; }    /* سماوي */

  /* الكتابة وزرار الإغلاق */
  #tabbrowser-tabs .tabbrowser-tab[selected] .tab-label,
  #tabbrowser-tabs .tabbrowser-tab[selected] .tab-close-button {
    color: rgb(var(--tab-fg-sel)) !important;
    fill: rgb(var(--tab-fg-sel)) !important;
  }

  /* الحدود: نفس لون الكتابة */
  #tabbrowser-tabs .tabbrowser-tab[selected]:not([usercontextid]) .tab-background::after {
    background: rgb(var(--tab-fg-sel)) !important;
  }
}


/* ==========================================================
   قائمة الهمبرغر (#appMenu-popup): تعديل صغير بس
   اللي طلع من فحص Browser Toolbox:  <slot part="content">  جوه الـ panel  =  rgb(39, 39, 39)  (معتم)
   القاعدة دي بتستهدف قائمة الهمبرغر بس، من غير ما تلمس أي panel تاني ولا التدرج.
   (البلوك الأكبر اللي كان هنا اتشال لأنه بوّظ الدارك: كان بيلغي التدرج عن كل الـ panels)
   ========================================================== */
#appMenu-popup::part(content) {
  background-color: transparent !important;
}

/* الـ slot (part=content) ميرسمش صندوق ولا خلفية: القائمة اليمين تبقى شفافة في الدارك والفاتح */
#appMenu-popup::part(content) {
  display: contents !important;
  background: none !important;
}


/* ==========================================================
   الفاتح: تدرج الشريط وقائمته والقائمة اليمين من لون الثيم نفسه (3 درجات)
   (في آخر الملف عشان يغلب --bar-grad / --glass-grad / --panel-grad اللي في بلوك الفاتح فوق)
   ========================================================== */
@media (prefers-color-scheme: light) {
  :root {
    /* لون الثيم. لو عايز لون تاني من الثيم غيّر السطر ده بس
       (جرّب --toolbar-bgcolor أو --toolbar-field-background-color) */
    --theme-base: var(--lwt-accent-color, #e8e6f0);

    --theme-alpha: 95%;   /* نسبة ظهور اللون: 95% = اللون ظاهر 95% والباقي شفاف (قلّلها = أشفّ) */

    /* التلات درجات: أفتح من لون الثيم نفسه، ومش ممكن تبقى أغمق منه أبداً.
       كل درجة = لون الثيم + فتح (l + خطوة)، يعني أفتح منه دايماً.
       --theme-step: حجم الخطوة بين الدرجات (كبّره = فرق أوضح بين التلات درجات).
       --theme-lmin: أقل فتح مسموح بيه للدرجة الأولى، عشان لو الثيم غامق/ملوّن النص الغامق يفضل مقروء.
       الدرجات بتتقفل عند 0.97 / 0.98 / 0.99 عشان ما تبقاش أبيض صافي. */
    --theme-step: 0.02;
    --theme-lmin: 0.80;
    --theme-cmin: 0.035;   /* أقل لونية: الثيم الرمادي/الفاتح جداً ياخد لمسة لون خفيفة */
    --theme-t1: oklch(from var(--theme-base)
      min(0.97, max(calc(l + var(--theme-step)), var(--theme-lmin)))
      clamp(var(--theme-cmin), calc(c * 1.3), 0.12) h);
    --theme-t2: oklch(from var(--theme-base)
      min(0.98, max(calc(l + 2 * var(--theme-step)), calc(var(--theme-lmin) + var(--theme-step))))
      clamp(var(--theme-cmin), calc(c * 1.2), 0.10) h);
    --theme-t3: oklch(from var(--theme-base)
      min(0.99, max(calc(l + 3 * var(--theme-step)), calc(var(--theme-lmin) + 2 * var(--theme-step))))
      clamp(var(--theme-cmin), calc(c * 1.1), 0.08) h);

    --bar-grad: linear-gradient(90deg,
      color-mix(in srgb, var(--theme-t1) var(--theme-alpha), transparent),
      color-mix(in srgb, var(--theme-t2) var(--theme-alpha), transparent),
      color-mix(in srgb, var(--theme-t3) var(--theme-alpha), transparent));

    --glass-grad: var(--bar-grad);
    --panel-grad: var(--bar-grad);   /* القائمة اليمين */

    /* حدود القوائم والقائمة اليمين: درجة أغمق من نفس لون خلفيتها (تدرج الثيم)
       --menu-border-dark: كل ما كبّرته الحدود بتبقى أغمق (النسبة المخلوطة بالأسود) */
    --menu-border-dark: 38%;
    --menu-border: color-mix(in srgb,
      color-mix(in srgb, var(--theme-t2), black var(--menu-border-dark)) 85%,
      transparent);
  }
}


/* ==========================================================
   الداكن: تدرج الشريط وقائمته والقائمة اليمين من لون الثيم (3 درجات)
   لو الثيم أسود/رمادي (مفيش لون حقيقي فيه) الطبقة دي بتختفي لوحدها
   وبيظهر تحتها التدرج القديم بالظبط (c1 / c2 / c3).
   (في آخر الملف عشان يغلب اللي فوق)
   ========================================================== */
@media (prefers-color-scheme: dark) {
  :root {
    --theme-base: var(--lwt-accent-color, #000);
    --theme-max-alpha: 0.6;

    /* التطابق مع الثيمين: 1 = نفس اللون بالظبط، 0 = لون مختلف.
       قيمة 0.05 هي المسامحة: كبّرها لو اللون الفعلي مختلف شوية، وصغّرها لو بيلقط ثيمات تانية. */
    /* purple starfield: #020412 */
    --match-a: clamp(0, 1 - (abs(l - 0.115) + abs(c - 0.036) * 2) / 0.05, 1);
    /* blue snow falling: #000000 */
    --match-b: clamp(0, 1 - (abs(l) + abs(c) * 2) / 0.05, 1);

    /* شفافية طبقة الثيم: صفر لو متطابق (يظهر التدرج القديم بس)، وإلا 0.80 */
    --theme-alpha-dark: calc((1 - max(var(--match-a), var(--match-b))) * var(--theme-max-alpha));

    --theme-d1: oklch(from var(--theme-base) clamp(0.20, calc(l + 0.04), 0.36) calc(c * 1.2) h / var(--theme-alpha-dark));
    --theme-d2: oklch(from var(--theme-base) clamp(0.26, calc(l + 0.10), 0.44) calc(c * 1.3) h / var(--theme-alpha-dark));
    --theme-d3: oklch(from var(--theme-base) clamp(0.32, calc(l + 0.16), 0.52) calc(c * 1.4) h / var(--theme-alpha-dark));

    --theme-layer: linear-gradient(90deg, var(--theme-d1), var(--theme-d2), var(--theme-d3));

    --bar-grad: var(--theme-layer),
      linear-gradient(90deg,
        rgba(var(--c1), var(--a-bar)),
        rgba(var(--c2), var(--a-bar)),
        rgba(var(--c3), var(--a-bar)));

    --menu-dim: 0.30;
    --menu-dim-layer: linear-gradient(rgba(0, 0, 0, var(--menu-dim)), rgba(0, 0, 0, var(--menu-dim)));

    --menu-grad: var(--theme-layer),
      var(--menu-dim-layer),
      linear-gradient(90deg,
        rgba(var(--c1), var(--a-panel)),
        rgba(var(--c2), var(--a-panel)),
        rgba(var(--c3), var(--a-panel)));

    --glass-grad: var(--menu-grad);
    --panel-grad: var(--menu-grad);

    --menu-border-dark: 20%;
    --menu-border-alpha: 85%;
    --menu-border: color-mix(in srgb,
      color-mix(in srgb,
        color-mix(in srgb, var(--theme-d2) 55%, rgb(var(--c2))),
        black var(--menu-border-dark)) var(--menu-border-alpha),
      transparent);
  }
}

/*.titlebar-buttonbox .titlebar-button {
  appearance: none !important;
  -moz-appearance: none !important;
  width: 14px !important;
  height: 14px !important;
  min-width: 14px !important;
  min-height: 14px !important;
  margin: 0 4px !important;
  padding: 0 !important;
  border-radius: 50% !important;
  align-self: center !important;
}

.titlebar-button .toolbarbutton-icon {
  opacity: 0 !important;
}
.titlebar-button:hover .toolbarbutton-icon {
  opacity: 0.6 !important;
}

.titlebar-close { background-color: #ff5f57 !important; }
.titlebar-min   { background-color:   #febc2e !important; }
.titlebar-max,
.titlebar-restore { background-color: #28c840 !important; }
*/


/* ============ Window buttons: macOS style (مطابق لـ gtk.css) ============ */
/* ============ Window buttons: macOS style ============ */

.titlebar-buttonbox .titlebar-button {
  appearance: none !important;
  -moz-appearance: none !important;
  width: 16px !important;
  height: 16px !important;
  min-width: 16px !important;
  min-height: 16px !important;
  margin: 0 4px !important;
  padding: 0 !important;
  border: none !important;
  border-radius: 9999px !important;
  box-shadow: none !important;
  align-self: center !important;
  background-image: none !important;
  transition: background-color 200ms cubic-bezier(0, 0, 0.2, 1),
              filter 200ms cubic-bezier(0, 0, 0.2, 1) !important;
}

/* الألوان */
.titlebar-close { background-color: #ff5f57 !important; }
.titlebar-min   { background-color: #febc2e !important; }
.titlebar-max,
.titlebar-restore { background-color: #28c840 !important; }

/* النافذة غير نشطة: رمادي */
:root:-moz-window-inactive .titlebar-button {
  background-color: #5a5a5a !important;
}



/* ============ Window buttons: macOS style ============ */

.titlebar-button,
.titlebar-close,
.titlebar-min,
.titlebar-max,
.titlebar-restore {
  appearance: none !important;
  -moz-appearance: none !important;
  -moz-default-appearance: none !important;
  background-image: none !important;
  box-shadow: none !important;
}

.titlebar-buttonbox .titlebar-button {
  width: 16px !important;
  height: 16px !important;
  min-width: 16px !important;
  min-height: 16px !important;
  margin: 0 4px !important;
  padding: 0 !important;
  border: none !important;
  border-radius: 9999px !important;
  align-self: center !important;
  transition: background-color 200ms cubic-bezier(0, 0, 0.2, 1),
              filter 200ms cubic-bezier(0, 0, 0.2, 1) !important;
}

.titlebar-close { background-color: #ff5f57 !important; }
.titlebar-min   { background-color: #febc2e !important; }
.titlebar-max,
.titlebar-restore { background-color: #28c840 !important; }

:root:-moz-window-inactive .titlebar-button {
  background-color: #5a5a5a !important;
}

.titlebar-button .toolbarbutton-icon {
  appearance: none !important;
  -moz-appearance: none !important;
  list-style-image: none !important;
  width: 16px !important;
  height: 16px !important;
  min-width: 16px !important;
  min-height: 16px !important;
  margin: 0 !important;
  padding: 0 !important;
  background-color: transparent !important;
  background-position: center !important;
  background-repeat: no-repeat !important;
  background-size: 16px 16px !important;
  opacity: 0 !important;
  transform: scale(0.7) !important;
  transition: opacity 200ms cubic-bezier(0, 0, 0.2, 1),
              transform 200ms cubic-bezier(0, 0, 0.2, 1) !important;
}

.titlebar-button:hover .toolbarbutton-icon {
  opacity: 1 !important;
  transform: scale(1) !important;
}

.titlebar-close .toolbarbutton-icon {
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16'%3E%3Cpath d='M5.5 5.5l5 5M10.5 5.5l-5 5' stroke='%234d0000' stroke-width='1.4' stroke-linecap='round'/%3E%3C/svg%3E") !important;
}

.titlebar-min .toolbarbutton-icon {
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16'%3E%3Cpath d='M4.5 8h7' stroke='%235a3a00' stroke-width='1.4' stroke-linecap='round'/%3E%3C/svg%3E") !important;
}

.titlebar-max .toolbarbutton-icon {
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16'%3E%3Cpath d='M6.8 5H11v4.2zM5 6.8V11h4.2z' fill='%23004d00'/%3E%3C/svg%3E") !important;
}

.titlebar-restore .toolbarbutton-icon {
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16'%3E%3Cpath d='M8.6 7.4V3.8l3.6 3.6zM7.4 8.6v3.6L3.8 8.6z' fill='%23004d00' stroke='%23004d00' stroke-width='0.9' stroke-linejoin='round'/%3E%3C/svg%3E") !important;
}

.titlebar-button:active {
  filter: brightness(0.8) !important;
}

:root:-moz-window-inactive .titlebar-button:hover {
  background-color: #5a5a5a !important;
  opacity: 0.85;
}
