# مصادر النماذج ثلاثية الأبعاد / Model credits

تستخدم صفحة «مرآة الأشعة» نموذجين محليين في المجلد `models/` (مسارات نسبية، تعمل على GitHub Pages):

| الملف | النموذج | المصدر | الرابط المباشر | الترخيص |
| --- | --- | --- | --- | --- |
| `models/human-skull.glb` | Human Skull (جمجمة كاملة بالأسنان ومحاجر العين، مع عقدة فك سفلي `Jaw` منفصلة) | Vinish.Dev — Free Human Skeleton 3D Models | https://vinish-models.pages.dev/human-skeleton-and-skulls/human-skull.glb | CC BY 4.0 |
| `models/hand-bones.glb` | Hand Bones (27 عظمة لليد، كل سلامية عقدة مستقلة قابلة للتحريك) | Vinish.Dev — Free Human Skeleton 3D Models | https://vinish-models.pages.dev/human-skeleton-and-skulls/hand-bones.glb | CC BY 4.0 |

صفحة المصدر والترخيص: https://vinish.dev/free-3d-models/human-skeleton  
رابط ترخيص CC BY 4.0: https://creativecommons.org/licenses/by/4.0/

تم تعديل النماذج برمجياً في المتصفح فقط (تبديل المواد إلى مادة أشعة شفافة، وإعادة تموضع العظام حسب نقاط MediaPipe)؛ لم تُعدّل ملفات GLB نفسها.

مكتبات التشغيل:
- Three.js r187 — https://threejs.org/ — MIT
- MediaPipe Tasks Vision 0.10.14 — https://developers.google.com/mediapipe — Apache 2.0
- خط Tajawal — Google Fonts — SIL Open Font License
