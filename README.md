# مكتبة drawsvg للغة APL

مكتبة drawsvg للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `drawsvg`.

## التثبيت

```
عمار مكتبة تحميل drawsvg
```

أو من داخل مشروعك:

```apl
استورد drawsvg
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `drawsvg`، فلازم تكون متسطبة:

```
pip install drawsvg
```

## الكلمات اللي بتضيفها

**248 عنصراً عربياً** (الدوال: 213، الثوابت: 35).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `دراوسفج_أنواع_دراوينج_بارينت_يليمينت` | `drawsvg.types.DrawingParentElement` | دالة |
| `دراوسفج_أنواع_دراوينج_بارينت_يليمينت_أدرج` | `drawsvg.types.DrawingParentElement.insert` | دالة |
| `دراوسفج_أنواع_دراوينج_بارينت_يليمينت_ألحق` | `drawsvg.types.DrawingParentElement.append` | دالة |
| `دراوسفج_أنواع_دراوينج_بارينت_يليمينت_اكتب_كونتينت` | `drawsvg.types.DrawingParentElement.write_content` | دالة |
| `دراوسفج_أنواع_دراوينج_بارينت_يليمينت_دراو` | `drawsvg.types.DrawingParentElement.draw` | دالة |
| `دراوسفج_أنواع_دراوينج_بارينت_يليمينت_مدّد` | `drawsvg.types.DrawingParentElement.extend` | دالة |
| `دراوسفج_أنواع_دراوينج_باسيك_يليمينت` | `drawsvg.types.DrawingBasicElement` | دالة |
| `دراوسفج_أنواع_دراوينج_باسيك_يليمينت_أضف_اتريبوت_مفتاح_تسلسل` | `drawsvg.types.DrawingBasicElement.add_attribute_key_sequence` | دالة |
| `دراوسفج_أنواع_دراوينج_باسيك_يليمينت_أضف_مفتاح_فرام` | `drawsvg.types.DrawingBasicElement.add_key_frame` | دالة |
| `دراوسفج_أنواع_دراوينج_باسيك_يليمينت_ألحق_انيم` | `drawsvg.types.DrawingBasicElement.append_anim` | دالة |
| `دراوسفج_أنواع_دراوينج_باسيك_يليمينت_ألحق_تيتل` | `drawsvg.types.DrawingBasicElement.append_title` | دالة |
| `دراوسفج_أنواع_دراوينج_باسيك_يليمينت_اكتب_تشيلدرين_كونتينت` | `drawsvg.types.DrawingBasicElement.write_children_content` | دالة |
| `دراوسفج_أنواع_دراوينج_باسيك_يليمينت_اكتب_سفج_ديفس` | `drawsvg.types.DrawingBasicElement.write_svg_defs` | دالة |
| `دراوسفج_أنواع_دراوينج_باسيك_يليمينت_اكتب_سفج_يليمينت` | `drawsvg.types.DrawingBasicElement.write_svg_element` | دالة |
| `دراوسفج_أنواع_دراوينج_باسيك_يليمينت_اكتب_كونتينت` | `drawsvg.types.DrawingBasicElement.write_content` | دالة |
| `دراوسفج_أنواع_دراوينج_باسيك_يليمينت_تشيك_تشيلدرين_الويد` | `drawsvg.types.DrawingBasicElement.check_children_allowed` | دالة |
| `دراوسفج_أنواع_دراوينج_باسيك_يليمينت_جلب_سفج_ديفس` | `drawsvg.types.DrawingBasicElement.get_svg_defs` | دالة |
| `دراوسفج_أنواع_دراوينج_باسيك_يليمينت_كل_تشيلدرين` | `drawsvg.types.DrawingBasicElement.all_children` | دالة |
| `دراوسفج_أنواع_دراوينج_باسيك_يليمينت_مدّد_انيم` | `drawsvg.types.DrawingBasicElement.extend_anim` | دالة |
| `دراوسفج_أنواع_دراوينج_باسيك_يليمينت_يكسترا_تشيلدرين_ويث_كونتيكست` | `drawsvg.types.DrawingBasicElement.extra_children_with_context` | دالة |
| `دراوسفج_أنواع_دراوينج_يليمينت` | `drawsvg.types.DrawingElement` | دالة |
| `دراوسفج_أنواع_دراوينج_يليمينت_اكتب_سفج_ديفس` | `drawsvg.types.DrawingElement.write_svg_defs` | دالة |
| `دراوسفج_أنواع_دراوينج_يليمينت_اكتب_سفج_يليمينت` | `drawsvg.types.DrawingElement.write_svg_element` | دالة |
| `دراوسفج_أنواع_دراوينج_يليمينت_جلب_سفج_ديفس` | `drawsvg.types.DrawingElement.get_svg_defs` | دالة |
| `دراوسفج_أنواع_دراوينج_يليمينت_جلب_لينكيد_يليمس` | `drawsvg.types.DrawingElement.get_linked_elems` | دالة |
| `دراوسفج_أنواع_كونتيكست` | `drawsvg.types.Context` | دالة |
| `دراوسفج_أنواع_كونتيكست_اكتب_سفج_دوكومينت_ارجس` | `drawsvg.types.Context.write_svg_document_args` | دالة |
| `دراوسفج_أنواع_كونتيكست_هل_اتر_ينفيرتيد` | `drawsvg.types.Context.is_attr_inverted` | دالة |
| `دراوسفج_أنواع_كونتيكست_وفيريد_ارجس` | `drawsvg.types.Context.override_args` | دالة |
| `دراوسفج_أنواع_كونتيكست_وفيريد_عرض_بوكس` | `drawsvg.types.Context.override_view_box` | دالة |
| `دراوسفج_أنواع_كونتيكست_يكسترا_بريبوست_دراوينج_يليمينتس` | `drawsvg.types.Context.extra_prepost_drawing_elements` | دالة |
| `دراوسفج_أنواع_كونتيكست_يكسترا_جافاسكريبت` | `drawsvg.types.Context.extra_javascript` | دالة |
| `دراوسفج_أنواع_كونتيكست_يكسترا_كس` | `drawsvg.types.Context.extra_css` | دالة |
| `دراوسفج_أنواع_كونتيكست_يكسترا_ونلود_جس` | `drawsvg.types.Context.extra_onload_js` | دالة |
| `دراوسفج_أنواع_لوكال_كونتيكست` | `drawsvg.types.LocalContext` | دالة |
| `دراوسفج_أنواع_لوكال_كونتيكست_اكتب_تاج_ارجس` | `drawsvg.types.LocalContext.write_tag_args` | دالة |
| `دراوسفج_أنواع_نورماليز_اتريبوت_اسم` | `drawsvg.types.normalize_attribute_name` | دالة |
| `دراوسفج_جوبيتير_جوبيتير_سفج_فرام` | `drawsvg.jupyter.JupyterSvgFrame` | دالة |
| `دراوسفج_جوبيتير_جوبيتير_سفج_يماج` | `drawsvg.jupyter.JupyterSvgImage` | دالة |
| `دراوسفج_جوبيتير_جوبيتير_سفج_ينلين` | `drawsvg.jupyter.JupyterSvgInline` | دالة |
| `دراوسفج_دراوينج_دراوينج` | `drawsvg.drawing.Drawing` | دالة |
| `دراوسفج_دراوينج_دراوينج_أدرج` | `drawsvg.drawing.Drawing.insert` | دالة |
| `دراوسفج_دراوينج_دراوينج_ألحق` | `drawsvg.drawing.Drawing.append` | دالة |
| `دراوسفج_دراوينج_دراوينج_ألحق_تيتل` | `drawsvg.drawing.Drawing.append_title` | دالة |
| `دراوسفج_دراوينج_دراوينج_ألحق_جافاسكريبت` | `drawsvg.drawing.Drawing.append_javascript` | دالة |
| `دراوسفج_دراوينج_دراوينج_ألحق_ديف` | `drawsvg.drawing.Drawing.append_def` | دالة |
| `دراوسفج_دراوينج_دراوينج_ألحق_كس` | `drawsvg.drawing.Drawing.append_css` | دالة |
| `دراوسفج_دراوينج_دراوينج_احذف` | `drawsvg.drawing.Drawing.remove` | دالة |
| `دراوسفج_دراوينج_دراوينج_اس_انيماتيون_فراميس` | `drawsvg.drawing.Drawing.as_animation_frames` | دالة |
| `دراوسفج_دراوينج_دراوينج_اس_جيف` | `drawsvg.drawing.Drawing.as_gif` | دالة |
| `دراوسفج_دراوينج_دراوينج_اس_سبريتيشيت` | `drawsvg.drawing.Drawing.as_spritesheet` | دالة |
| `دراوسفج_دراوينج_دراوينج_اس_سفج` | `drawsvg.drawing.Drawing.as_svg` | دالة |
| `دراوسفج_دراوينج_دراوينج_اس_فيديو` | `drawsvg.drawing.Drawing.as_video` | دالة |
| `دراوسفج_دراوينج_دراوينج_اس_مب_4` | `drawsvg.drawing.Drawing.as_mp4` | دالة |
| `دراوسفج_دراوينج_دراوينج_اس_هتمل` | `drawsvg.drawing.Drawing.as_html` | دالة |
| `دراوسفج_دراوينج_دراوينج_اعكس` | `drawsvg.drawing.Drawing.reverse` | دالة |
| `دراوسفج_دراوينج_دراوينج_امسح` | `drawsvg.drawing.Drawing.clear` | دالة |
| `دراوسفج_دراوينج_دراوينج_دراو` | `drawsvg.drawing.Drawing.draw` | دالة |
| `دراوسفج_دراوينج_دراوينج_دراو_ديف` | `drawsvg.drawing.Drawing.draw_def` | دالة |
| `دراوسفج_دراوينج_دراوينج_ديسبلي_يفرام` | `drawsvg.drawing.Drawing.display_iframe` | دالة |
| `دراوسفج_دراوينج_دراوينج_ديسبلي_يماج` | `drawsvg.drawing.Drawing.display_image` | دالة |
| `دراوسفج_دراوينج_دراوينج_ديسبلي_ينلين` | `drawsvg.drawing.Drawing.display_inline` | دالة |
| `دراوسفج_دراوينج_دراوينج_راستيريز` | `drawsvg.drawing.Drawing.rasterize` | دالة |
| `دراوسفج_دراوينج_دراوينج_ساف_بنج` | `drawsvg.drawing.Drawing.save_png` | دالة |
| `دراوسفج_دراوينج_دراوينج_ساف_جيف` | `drawsvg.drawing.Drawing.save_gif` | دالة |
| `دراوسفج_دراوينج_دراوينج_ساف_سبريتيشيت` | `drawsvg.drawing.Drawing.save_spritesheet` | دالة |
| `دراوسفج_دراوينج_دراوينج_ساف_سفج` | `drawsvg.drawing.Drawing.save_svg` | دالة |
| `دراوسفج_دراوينج_دراوينج_ساف_فيديو` | `drawsvg.drawing.Drawing.save_video` | دالة |
| `دراوسفج_دراوينج_دراوينج_ساف_مب_4` | `drawsvg.drawing.Drawing.save_mp4` | دالة |
| `دراوسفج_دراوينج_دراوينج_ساف_هتمل` | `drawsvg.drawing.Drawing.save_html` | دالة |
| `دراوسفج_دراوينج_دراوينج_ضبط_بيكسيل_سكال` | `drawsvg.drawing.Drawing.set_pixel_scale` | دالة |
| `دراوسفج_دراوينج_دراوينج_ضبط_ريندير_حجم` | `drawsvg.drawing.Drawing.set_render_size` | دالة |
| `دراوسفج_دراوينج_دراوينج_عدد` | `drawsvg.drawing.Drawing.count` | دالة |
| `دراوسفج_دراوينج_دراوينج_فهرس` | `drawsvg.drawing.Drawing.index` | دالة |
| `دراوسفج_دراوينج_دراوينج_كالك_ريندير_حجم` | `drawsvg.drawing.Drawing.calc_render_size` | دالة |
| `دراوسفج_دراوينج_دراوينج_كل_جافاسكريبت` | `drawsvg.drawing.Drawing.all_javascript` | دالة |
| `دراوسفج_دراوينج_دراوينج_كل_كس` | `drawsvg.drawing.Drawing.all_css` | دالة |
| `دراوسفج_دراوينج_دراوينج_كل_يليمينتس` | `drawsvg.drawing.Drawing.all_elements` | دالة |
| `دراوسفج_دراوينج_دراوينج_مدّد` | `drawsvg.drawing.Drawing.extend` | دالة |
| `دراوسفج_دراوينج_دراوينج_يمبيد_جوجل_فونت` | `drawsvg.drawing.Drawing.embed_google_font` | دالة |
| `دراوسفج_ديفس_باتيرن` | `drawsvg.defs.Pattern` | دالة |
| `دراوسفج_ديفس_جرادينت_إيقاف` | `drawsvg.defs.GradientStop` | دالة |
| `دراوسفج_ديفس_دراوينج_ديف` | `drawsvg.defs.DrawingDef` | دالة |
| `دراوسفج_ديفس_دراوينج_ديف_جلب_سفج_ديفس` | `drawsvg.defs.DrawingDef.get_svg_defs` | دالة |
| `دراوسفج_ديفس_دراوينج_ديف_سوب` | `drawsvg.defs.DrawingDefSub` | دالة |
| `دراوسفج_ديفس_راديال_جرادينت` | `drawsvg.defs.RadialGradient` | دالة |
| `دراوسفج_ديفس_راديال_جرادينت_أضف_إيقاف` | `drawsvg.defs.RadialGradient.add_stop` | دالة |
| `دراوسفج_ديفس_صفّي` | `drawsvg.defs.Filter` | دالة |
| `دراوسفج_ديفس_صفّي_عنصر` | `drawsvg.defs.FilterItem` | دالة |
| `دراوسفج_ديفس_كليب_مسار` | `drawsvg.defs.ClipPath` | دالة |
| `دراوسفج_ديفس_لينير_جرادينت` | `drawsvg.defs.LinearGradient` | دالة |
| `دراوسفج_ديفس_لينير_جرادينت_أضف_إيقاف` | `drawsvg.defs.LinearGradient.add_stop` | دالة |
| `دراوسفج_ديفس_ماركير` | `drawsvg.defs.Marker` | دالة |
| `دراوسفج_ديفس_ماسك` | `drawsvg.defs.Mask` | دالة |
| `دراوسفج_راستير_تأخير_يمبورت_كيرو` | `drawsvg.raster.delay_import_cairo` | دالة |
| `دراوسفج_راستير_تأخير_يمبورت_يماجيو` | `drawsvg.raster.delay_import_imageio` | دالة |
| `دراوسفج_راستير_راستير` | `drawsvg.raster.Raster` | دالة |
| `دراوسفج_راستير_راستير_اس_بيانات_وري` | `drawsvg.raster.Raster.as_data_uri` | دالة |
| `دراوسفج_راستير_راستير_ساف_بنج` | `drawsvg.raster.Raster.save_png` | دالة |
| `دراوسفج_راستير_راستير_فروم_ار` | `drawsvg.raster.Raster.from_arr` | دالة |
| `دراوسفج_راستير_راستير_فروم_سفج` | `drawsvg.raster.Raster.from_svg` | دالة |
| `دراوسفج_راستير_راستير_فروم_سفج_إلى_ملف` | `drawsvg.raster.Raster.from_svg_to_file` | دالة |
| `دراوسفج_فرام_انيماتيون_فرام_انيمات_جوبيتير` | `drawsvg.frame_animation.frame_animate_jupyter` | دالة |
| `دراوسفج_فرام_انيماتيون_فرام_انيمات_سبريتيشيت` | `drawsvg.frame_animation.frame_animate_spritesheet` | دالة |
| `دراوسفج_فرام_انيماتيون_فرام_انيمات_فيديو` | `drawsvg.frame_animation.frame_animate_video` | دالة |
| `دراوسفج_فرام_انيماتيون_فرام_انيماتيون` | `drawsvg.frame_animation.FrameAnimation` | دالة |
| `دراوسفج_فرام_انيماتيون_فرام_انيماتيون_ألحق_فرام` | `drawsvg.frame_animation.FrameAnimation.append_frame` | دالة |
| `دراوسفج_فرام_انيماتيون_فرام_انيماتيون_دراو_فرام` | `drawsvg.frame_animation.FrameAnimation.draw_frame` | دالة |
| `دراوسفج_فرام_انيماتيون_فرام_انيماتيون_ساف_سبريتيشيت` | `drawsvg.frame_animation.FrameAnimation.save_spritesheet` | دالة |
| `دراوسفج_فرام_انيماتيون_فرام_انيماتيون_ساف_فيديو` | `drawsvg.frame_animation.FrameAnimation.save_video` | دالة |
| `دراوسفج_فرام_انيماتيون_فرام_انيماتيون_كونتيكست` | `drawsvg.frame_animation.FrameAnimationContext` | دالة |
| `دراوسفج_فرام_انيماتيون_فرام_انيماتيون_كونتيكست_دراو_جوبيتير_فرام` | `drawsvg.frame_animation.FrameAnimationContext.draw_jupyter_frame` | دالة |
| `دراوسفج_فونت_يمبيد_دونلود_جوجل_فونت_كس` | `drawsvg.font_embed.download_google_font_css` | دالة |
| `دراوسفج_فونت_يمبيد_دونلود_ورل` | `drawsvg.font_embed.download_url` | دالة |
| `دراوسفج_فونت_يمبيد_دونلود_ورل_إلى_بيانات_وري` | `drawsvg.font_embed.download_url_to_data_uri` | دالة |
| `دراوسفج_فونت_يمبيد_يمبيد_كس_ريساورسيس` | `drawsvg.font_embed.embed_css_resources` | دالة |
| `دراوسفج_فيديو_تأخير_يمبورت_نب_يماجيو` | `drawsvg.video.delay_import_np_imageio` | دالة |
| `دراوسفج_فيديو_راستير_فيديو` | `drawsvg.video.RasterVideo` | دالة |
| `دراوسفج_فيديو_راستير_فيديو_اس_بيانات_وري` | `drawsvg.video.RasterVideo.as_data_uri` | دالة |
| `دراوسفج_فيديو_راستير_فيديو_ساف_فيديو` | `drawsvg.video.RasterVideo.save_video` | دالة |
| `دراوسفج_فيديو_راستير_فيديو_فروم_فراميس` | `drawsvg.video.RasterVideo.from_frames` | دالة |
| `دراوسفج_فيديو_ريندير_سبريتيشيت` | `drawsvg.video.render_spritesheet` | دالة |
| `دراوسفج_فيديو_ريندير_سفج_فراميس` | `drawsvg.video.render_svg_frames` | دالة |
| `دراوسفج_فيديو_ساف_سبريتيشيت` | `drawsvg.video.save_spritesheet` | دالة |
| `دراوسفج_فيديو_ساف_فيديو` | `drawsvg.video.save_video` | دالة |
| `دراوسفج_ناتيف_انيماتيون_بليباك_كونترول_وي_دراو_سكروب` | `drawsvg.native_animation.playback_control_ui.draw_scrub` | دالة |
| `دراوسفج_ناتيف_انيماتيون_سينسيد_انيماتيون_انيمات_نص_تسلسل` | `drawsvg.native_animation.synced_animation.animate_text_sequence` | دالة |
| `دراوسفج_ناتيف_انيماتيون_سينسيد_انيماتيون_انيمات_يليمينت_تسلسل` | `drawsvg.native_animation.synced_animation.animate_element_sequence` | دالة |
| `دراوسفج_ناتيف_انيماتيون_سينسيد_انيماتيون_انيماتيد_اتريبوت_تيميلين` | `drawsvg.native_animation.synced_animation.AnimatedAttributeTimeline` | دالة |
| `دراوسفج_ناتيف_انيماتيون_سينسيد_انيماتيون_انيماتيد_اتريبوت_تيميلين_ألحق` | `drawsvg.native_animation.synced_animation.AnimatedAttributeTimeline.append` | دالة |
| `دراوسفج_ناتيف_انيماتيون_سينسيد_انيماتيون_انيماتيد_اتريبوت_تيميلين_اس_انيمات_يليمينت` | `drawsvg.native_animation.synced_animation.AnimatedAttributeTimeline.as_animate_element` | دالة |
| `دراوسفج_ناتيف_انيماتيون_سينسيد_انيماتيون_انيماتيد_اتريبوت_تيميلين_مدّد` | `drawsvg.native_animation.synced_animation.AnimatedAttributeTimeline.extend` | دالة |
| `دراوسفج_ناتيف_انيماتيون_سينسيد_انيماتيون_انيماتيد_اتريبوت_تيميلين_ينتيربولات_عند_وقت` | `drawsvg.native_animation.synced_animation.AnimatedAttributeTimeline.interpolate_at_time` | دالة |
| `دراوسفج_ناتيف_انيماتيون_سينسيد_انيماتيون_انيماتيون_هيلبير_بيانات` | `drawsvg.native_animation.synced_animation.AnimationHelperData` | دالة |
| `دراوسفج_ناتيف_انيماتيون_سينسيد_انيماتيون_انيماتيون_هيلبير_بيانات_أضف_اتريبوت_مفتاح_تسلسل` | `drawsvg.native_animation.synced_animation.AnimationHelperData.add_attribute_key_sequence` | دالة |
| `دراوسفج_ناتيف_انيماتيون_سينسيد_انيماتيون_انيماتيون_هيلبير_بيانات_أضف_مفتاح_فرام` | `drawsvg.native_animation.synced_animation.AnimationHelperData.add_key_frame` | دالة |
| `دراوسفج_ناتيف_انيماتيون_سينسيد_انيماتيون_انيماتيون_هيلبير_بيانات_تشيلدرين_ويث_كونتيكست` | `drawsvg.native_animation.synced_animation.AnimationHelperData.children_with_context` | دالة |
| `دراوسفج_ناتيف_انيماتيون_سينسيد_انيماتيون_انيماتيون_هيلبير_بيانات_ينتيربولات_عند_وقت` | `drawsvg.native_animation.synced_animation.AnimationHelperData.interpolate_at_time` | دالة |
| `دراوسفج_ناتيف_انيماتيون_سينسيد_انيماتيون_سينسيد_انيماتيون_إعداد` | `drawsvg.native_animation.synced_animation.SyncedAnimationConfig` | دالة |
| `دراوسفج_ناتيف_انيماتيون_سينسيد_انيماتيون_سينسيد_انيماتيون_إعداد_كونترولس_دراو_فونكتيون` | `drawsvg.native_animation.synced_animation.SyncedAnimationConfig.controls_draw_function` | دالة |
| `دراوسفج_ناتيف_انيماتيون_سينسيد_انيماتيون_سينسيد_انيماتيون_إعداد_وفيريد_ارجس` | `drawsvg.native_animation.synced_animation.SyncedAnimationConfig.override_args` | دالة |
| `دراوسفج_ناتيف_انيماتيون_سينسيد_انيماتيون_سينسيد_انيماتيون_إعداد_يكسترا_جافاسكريبت` | `drawsvg.native_animation.synced_animation.SyncedAnimationConfig.extra_javascript` | دالة |
| `دراوسفج_ناتيف_انيماتيون_سينسيد_انيماتيون_سينسيد_انيماتيون_إعداد_يكسترا_دراوينج_يليمينتس` | `drawsvg.native_animation.synced_animation.SyncedAnimationConfig.extra_drawing_elements` | دالة |
| `دراوسفج_ناتيف_انيماتيون_سينسيد_انيماتيون_سينسيد_انيماتيون_إعداد_يكسترا_كس` | `drawsvg.native_animation.synced_animation.SyncedAnimationConfig.extra_css` | دالة |
| `دراوسفج_ناتيف_انيماتيون_سينسيد_انيماتيون_سينسيد_انيماتيون_إعداد_يكسترا_ونلود_جس` | `drawsvg.native_animation.synced_animation.SyncedAnimationConfig.extra_onload_js` | دالة |
| `دراوسفج_ناتيف_انيماتيون_سينسيد_انيماتيون_لينير_ينتيربولات_قيمة` | `drawsvg.native_animation.synced_animation.linear_interpolate_value` | دالة |
| `دراوسفج_ورل_ينكود_بايتات_اس_بيانات_وري` | `drawsvg.url_encode.bytes_as_data_uri` | دالة |
| `دراوسفج_ورل_ينكود_سفج_اس_بيانات_وري` | `drawsvg.url_encode.svg_as_data_uri` | دالة |
| `دراوسفج_ورل_ينكود_سفج_اس_وتف_8_بيانات_وري` | `drawsvg.url_encode.svg_as_utf8_data_uri` | دالة |
| `دراوسفج_ويدجيتس_اسينك_انيماتيون_اسينك_انيماتيون` | `drawsvg.widgets.async_animation.AsyncAnimation` | دالة |
| `دراوسفج_ويدجيتس_اسينك_انيماتيون_اسينك_انيماتيون_ضبط_دراو_فرام` | `drawsvg.widgets.async_animation.AsyncAnimation.set_draw_frame` | دالة |
| `دراوسفج_ويدجيتس_دراوينج_ويدجيت_دراوينج_ويدجيت` | `drawsvg.widgets.drawing_widget.DrawingWidget` | دالة |
| `دراوسفج_ويدجيتس_دراوينج_ويدجيت_دراوينج_ويدجيت_تيميد` | `drawsvg.widgets.drawing_widget.DrawingWidget.timed` | دالة |
| `دراوسفج_ويدجيتس_دراوينج_ويدجيت_دراوينج_ويدجيت_ريفريش` | `drawsvg.widgets.drawing_widget.DrawingWidget.refresh` | دالة |
| `دراوسفج_ويدجيتس_دراوينج_ويدجيت_دراوينج_ويدجيت_عند_استثناء` | `drawsvg.widgets.drawing_widget.DrawingWidget.on_exception` | دالة |
| `دراوسفج_ويدجيتس_دراوينج_ويدجيت_دراوينج_ويدجيت_ماوسيدون` | `drawsvg.widgets.drawing_widget.DrawingWidget.mousedown` | دالة |
| `دراوسفج_ويدجيتس_دراوينج_ويدجيت_دراوينج_ويدجيت_ماوسيموف` | `drawsvg.widgets.drawing_widget.DrawingWidget.mousemove` | دالة |
| `دراوسفج_ويدجيتس_دراوينج_ويدجيت_دراوينج_ويدجيت_ماوسيوب` | `drawsvg.widgets.drawing_widget.DrawingWidget.mouseup` | دالة |
| `دراوسفج_يليمينتس_T_سبان` | `drawsvg.elements.TSpan` | دالة |
| `دراوسفج_يليمينتس_أسطر` | `drawsvg.elements.Lines` | دالة |
| `دراوسفج_يليمينتس_ارك` | `drawsvg.elements.Arc` | دالة |
| `دراوسفج_يليمينتس_ارك_سطر` | `drawsvg.elements.ArcLine` | دالة |
| `دراوسفج_يليمينتس_انيمات` | `drawsvg.elements.Animate` | دالة |
| `دراوسفج_يليمينتس_انيمات_ترانسفورم` | `drawsvg.elements.AnimateTransform` | دالة |
| `دراوسفج_يليمينتس_انيمات_جلب_سفج_ديفس` | `drawsvg.elements.Animate.get_svg_defs` | دالة |
| `دراوسفج_يليمينتس_انيمات_جلب_لينكيد_يليمس` | `drawsvg.elements.Animate.get_linked_elems` | دالة |
| `دراوسفج_يليمينتس_انيمات_موتيون` | `drawsvg.elements.AnimateMotion` | دالة |
| `دراوسفج_يليمينتس_انيماتابل_سطر` | `drawsvg.elements.AnimatableLine` | دالة |
| `دراوسفج_يليمينتس_تجاهل` | `drawsvg.elements.Discard` | دالة |
| `دراوسفج_يليمينتس_تيتل` | `drawsvg.elements.Title` | دالة |
| `دراوسفج_يليمينتس_جمّع` | `drawsvg.elements.Group` | دالة |
| `دراوسفج_يليمينتس_راو` | `drawsvg.elements.Raw` | دالة |
| `دراوسفج_يليمينتس_راو_اكتب_سفج_يليمينت` | `drawsvg.elements.Raw.write_svg_element` | دالة |
| `دراوسفج_يليمينتس_راو_تشيك_تشيلدرين_الويد` | `drawsvg.elements.Raw.check_children_allowed` | دالة |
| `دراوسفج_يليمينتس_راو_جلب_سفج_ديفس` | `drawsvg.elements.Raw.get_svg_defs` | دالة |
| `دراوسفج_يليمينتس_ريكتانجل` | `drawsvg.elements.Rectangle` | دالة |
| `دراوسفج_يليمينتس_سطر` | `drawsvg.elements.Line` | دالة |
| `دراوسفج_يليمينتس_سيركل` | `drawsvg.elements.Circle` | دالة |
| `دراوسفج_يليمينتس_ضبط` | `drawsvg.elements.Set` | دالة |
| `دراوسفج_يليمينتس_فوريجن_وبجيكت` | `drawsvg.elements.ForeignObject` | دالة |
| `دراوسفج_يليمينتس_فوريجن_وبجيكت_اكتب_كونتينت` | `drawsvg.elements.ForeignObject.write_content` | دالة |
| `دراوسفج_يليمينتس_مسار` | `drawsvg.elements.Path` | دالة |
| `دراوسفج_يليمينتس_مسار_A` | `drawsvg.elements.Path.A` | دالة |
| `دراوسفج_يليمينتس_مسار_C` | `drawsvg.elements.Path.C` | دالة |
| `دراوسفج_يليمينتس_مسار_H` | `drawsvg.elements.Path.H` | دالة |
| `دراوسفج_يليمينتس_مسار_L` | `drawsvg.elements.Path.L` | دالة |
| `دراوسفج_يليمينتس_مسار_M` | `drawsvg.elements.Path.M` | دالة |
| `دراوسفج_يليمينتس_مسار_Q` | `drawsvg.elements.Path.Q` | دالة |
| `دراوسفج_يليمينتس_مسار_S` | `drawsvg.elements.Path.S` | دالة |
| `دراوسفج_يليمينتس_مسار_T` | `drawsvg.elements.Path.T` | دالة |
| `دراوسفج_يليمينتس_مسار_V` | `drawsvg.elements.Path.V` | دالة |
| `دراوسفج_يليمينتس_مسار_Z` | `drawsvg.elements.Path.Z` | دالة |
| `دراوسفج_يليمينتس_مسار_ألحق` | `drawsvg.elements.Path.append` | دالة |
| `دراوسفج_يليمينتس_مسار_ا` | `drawsvg.elements.Path.a` | دالة |
| `دراوسفج_يليمينتس_مسار_ارك` | `drawsvg.elements.Path.arc` | دالة |
| `دراوسفج_يليمينتس_مسار_ت` | `drawsvg.elements.Path.t` | دالة |
| `دراوسفج_يليمينتس_مسار_س` | `drawsvg.elements.Path.s` | دالة |
| `دراوسفج_يليمينتس_مسار_ف` | `drawsvg.elements.Path.v` | دالة |
| `دراوسفج_يليمينتس_مسار_ق` | `drawsvg.elements.Path.q` | دالة |
| `دراوسفج_يليمينتس_مسار_ك` | `drawsvg.elements.Path.c` | دالة |
| `دراوسفج_يليمينتس_مسار_ل` | `drawsvg.elements.Path.l` | دالة |
| `دراوسفج_يليمينتس_مسار_م` | `drawsvg.elements.Path.m` | دالة |
| `دراوسفج_يليمينتس_مسار_ه` | `drawsvg.elements.Path.h` | دالة |
| `دراوسفج_يليمينتس_نص` | `drawsvg.elements.Text` | دالة |
| `دراوسفج_يليمينتس_نص_ألحق_سطر` | `drawsvg.elements.Text.append_line` | دالة |
| `دراوسفج_يليمينتس_نص_اكتب_تشيلدرين_كونتينت` | `drawsvg.elements.Text.write_children_content` | دالة |
| `دراوسفج_يليمينتس_نص_اكتب_كونتينت` | `drawsvg.elements.Text.write_content` | دالة |
| `دراوسفج_يليمينتس_نو_يليمينت` | `drawsvg.elements.NoElement` | دالة |
| `دراوسفج_يليمينتس_نو_يليمينت_اكتب_سفج_يليمينت` | `drawsvg.elements.NoElement.write_svg_element` | دالة |
| `دراوسفج_يليمينتس_وس` | `drawsvg.elements.Use` | دالة |
| `دراوسفج_يليمينتس_يسكاب_كداتا` | `drawsvg.elements.escape_cdata` | دالة |
| `دراوسفج_يليمينتس_يليبس` | `drawsvg.elements.Ellipse` | دالة |
| `دراوسفج_يليمينتس_يماج` | `drawsvg.elements.Image` | دالة |
| `دراوسفج_أنواع_دراوينج_باسيك_يليمينت_TAG_NAME` | `drawsvg.types.DrawingBasicElement.TAG_NAME` | ثابت |
| `دراوسفج_دراوينج_SVG_CSS_FMT` | `drawsvg.drawing.SVG_CSS_FMT` | ثابت |
| `دراوسفج_دراوينج_SVG_END` | `drawsvg.drawing.SVG_END` | ثابت |
| `دراوسفج_دراوينج_SVG_JS_FMT` | `drawsvg.drawing.SVG_JS_FMT` | ثابت |
| `دراوسفج_دراوينج_SVG_START` | `drawsvg.drawing.SVG_START` | ثابت |
| `دراوسفج_دراوينج_XML_هيدير` | `drawsvg.drawing.XML_HEADER` | ثابت |
| `دراوسفج_ديفس_باتيرن_TAG_NAME` | `drawsvg.defs.Pattern.TAG_NAME` | ثابت |
| `دراوسفج_ديفس_جرادينت_إيقاف_TAG_NAME` | `drawsvg.defs.GradientStop.TAG_NAME` | ثابت |
| `دراوسفج_ديفس_راديال_جرادينت_TAG_NAME` | `drawsvg.defs.RadialGradient.TAG_NAME` | ثابت |
| `دراوسفج_ديفس_صفّي_TAG_NAME` | `drawsvg.defs.Filter.TAG_NAME` | ثابت |
| `دراوسفج_ديفس_كليب_مسار_TAG_NAME` | `drawsvg.defs.ClipPath.TAG_NAME` | ثابت |
| `دراوسفج_ديفس_لينير_جرادينت_TAG_NAME` | `drawsvg.defs.LinearGradient.TAG_NAME` | ثابت |
| `دراوسفج_ديفس_ماركير_TAG_NAME` | `drawsvg.defs.Marker.TAG_NAME` | ثابت |
| `دراوسفج_ديفس_ماسك_TAG_NAME` | `drawsvg.defs.Mask.TAG_NAME` | ثابت |
| `دراوسفج_ناتيف_انيماتيون_بليباك_كونترول_جس_SVG_JS_كونتينت` | `drawsvg.native_animation.playback_control_js.SVG_JS_CONTENT` | ثابت |
| `دراوسفج_ناتيف_انيماتيون_بليباك_كونترول_جس_SVG_ونلود` | `drawsvg.native_animation.playback_control_js.SVG_ONLOAD` | ثابت |
| `دراوسفج_ورل_ينكود_STRIP_CHARS` | `drawsvg.url_encode.STRIP_CHARS` | ثابت |
| `دراوسفج_يليمينتس_T_سبان_TAG_NAME` | `drawsvg.elements.TSpan.TAG_NAME` | ثابت |
| `دراوسفج_يليمينتس_انيمات_TAG_NAME` | `drawsvg.elements.Animate.TAG_NAME` | ثابت |
| `دراوسفج_يليمينتس_انيمات_ترانسفورم_TAG_NAME` | `drawsvg.elements.AnimateTransform.TAG_NAME` | ثابت |
| `دراوسفج_يليمينتس_انيمات_موتيون_TAG_NAME` | `drawsvg.elements.AnimateMotion.TAG_NAME` | ثابت |
| `دراوسفج_يليمينتس_انيماتابل_سطر_TAG_NAME` | `drawsvg.elements.AnimatableLine.TAG_NAME` | ثابت |
| `دراوسفج_يليمينتس_تجاهل_TAG_NAME` | `drawsvg.elements.Discard.TAG_NAME` | ثابت |
| `دراوسفج_يليمينتس_تيتل_TAG_NAME` | `drawsvg.elements.Title.TAG_NAME` | ثابت |
| `دراوسفج_يليمينتس_جمّع_TAG_NAME` | `drawsvg.elements.Group.TAG_NAME` | ثابت |
| `دراوسفج_يليمينتس_ريكتانجل_TAG_NAME` | `drawsvg.elements.Rectangle.TAG_NAME` | ثابت |
| `دراوسفج_يليمينتس_سيركل_TAG_NAME` | `drawsvg.elements.Circle.TAG_NAME` | ثابت |
| `دراوسفج_يليمينتس_ضبط_TAG_NAME` | `drawsvg.elements.Set.TAG_NAME` | ثابت |
| `دراوسفج_يليمينتس_فوريجن_وبجيكت_TAG_NAME` | `drawsvg.elements.ForeignObject.TAG_NAME` | ثابت |
| `دراوسفج_يليمينتس_مسار_TAG_NAME` | `drawsvg.elements.Path.TAG_NAME` | ثابت |
| `دراوسفج_يليمينتس_نص_TAG_NAME` | `drawsvg.elements.Text.TAG_NAME` | ثابت |
| `دراوسفج_يليمينتس_وس_TAG_NAME` | `drawsvg.elements.Use.TAG_NAME` | ثابت |
| `دراوسفج_يليمينتس_يليبس_TAG_NAME` | `drawsvg.elements.Ellipse.TAG_NAME` | ثابت |
| `دراوسفج_يليمينتس_يماج_MIME_افتراضي` | `drawsvg.elements.Image.MIME_DEFAULT` | ثابت |
| `دراوسفج_يليمينتس_يماج_TAG_NAME` | `drawsvg.elements.Image.TAG_NAME` | ثابت |
