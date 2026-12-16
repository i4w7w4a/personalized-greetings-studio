# Библиотека промптов

Шаблоны написаны на английском, потому что многие генераторы стабильно понимают такие описания. Если ваш сервис лучше работает на русском, переведите текст, сохранив структуру. Загрузите фото в поле референса, затем вставьте нужный промпт.

Меняйте текст в квадратных скобках. Вставляйте только один стилевой блок из [каталога](style-catalog.md). Функции reference strength, character reference и negative prompt называются по-разному в разных сервисах.

## A. Тест стиля по фото

Используйте один и тот же текст для всех стилевых вариантов. Заменяйте только блок Style.

    Use the attached reference photo or photos as identity references for the same real person. Create one original cartoon character based on this person. Preserve the person's recognizable facial structure, approximate age, skin tone, hairstyle, hair color, eye color when visible, body type, glasses and other distinctive features. Keep the person's identity recognizable while translating it into the requested visual style. Do not beautify, de-age, or redesign the person's defining features.
    
    Character details to preserve: [3–8 specific traits from the appearance notes].
    
    Outfit: [the same simple outfit for every style test].
    
    Expression: [friendly neutral expression / requested expression].
    
    Pose and framing: [waist-up portrait / full body, facing camera, relaxed neutral pose].
    
    Background: simple pale neutral background with no objects.
    
    Style: [paste exactly one Style block from the style catalog].
    
    Show one person only, one image only, clean silhouette, consistent anatomy, clear face, no text, no labels, no watermark, no logo, no collage, no extra characters.

Для честного сравнения стиля используйте одни и те же исходные фото, черты внешности, одежду, выражение, позу, фон и кадр. Создавайте каждый вариант отдельно.

## B. Главное изображение персонажа

Сначала выберите лучший стиль теста. Затем приложите выбранный вариант и, при необходимости, исходные фото.

    Use the approved character image as the primary visual reference and the attached real-person photos only to confirm identity details. Create a clean canonical reference image of this same character.
    
    Preserve exactly: [approved face, hairstyle, age impression, skin tone, body proportions, glasses or other distinctive details]. Preserve outfit: [approved outfit]. Preserve the approved visual style: [paste the chosen Style block].
    
    Show the character standing full body in a relaxed neutral pose, facing slightly toward the camera. Use a simple uncluttered light background and even studio lighting. Make the face, clothing and silhouette easy to inspect. One character only, no props unless listed here: [optional prop]. No text, logo, collage or watermark.

Сохраните этот кадр как основной референс персонажа. Не заменяйте его случайной удачной сценой.

## C. Один вид для turnaround-листа

Генерируйте каждый ракурс отдельно с приложенным утверждённым главным изображением.

    Use the attached approved character reference. Create the same character from this exact view: [front view / three-quarter view / left profile / back view].
    
    Keep the same face design, hairstyle, age impression, body proportions, outfit, accessories, colors and visual style as the reference. Show the full body in a relaxed neutral standing pose. Keep arms slightly away from the torso so the outfit silhouette is visible. Use a plain light background and even studio lighting. Center the character, with no perspective distortion.
    
    One character, one view, one image. Do not add a multi-panel layout, text, labels, props, a new outfit, or a new interpretation of the character.

Если генератор может делать multi-view sheet надёжно, попросите front, three-quarter, side, and back views in a clean four-panel character turnaround sheet. Всё равно проверьте каждый вид отдельно и при необходимости перегенерируйте.

## D. Выражение лица

Для стабильного лица генерируйте выражения по одному или по 2–3 изображения за раз.

    Use the attached approved character reference. Keep the same identity, face shape, hairstyle, age impression, skin tone and visual style. Create a close-up portrait with this expression: [joyful / surprised / tender / laughing / thoughtful / excited].
    
    Keep the camera angle, lighting, crop and background simple and consistent with the approved portrait. Make the emotion readable and natural. No text, no extra person, no face redesign, no accessories that are absent from the reference.

## E. Кадр праздничного видео

Прикладывайте основной референс персонажа и нужные утверждённые дополнительные референсы. Один промпт — один кадр.

    Use the attached approved character reference. Keep the same recognizable identity, face, hairstyle, age impression, body proportions, outfit, accessories, colors and visual style. The character is [one simple action].
    
    Scene: [location, season, time of day, a few important objects].
    
    Emotion: [one clear emotion].
    
    Composition: [close-up / medium shot / full shot], [where the character is placed in frame].
    
    Lighting and mood: [short description].
    
    Aspect ratio: [vertical 9:16 / horizontal 16:9 / square 1:1].
    
    Show one clear moment, with a readable face and natural anatomy. Keep the background supportive and uncluttered. No text in the image, no subtitles, no logos, no extra characters unless specified, no change of outfit or character design.

Для нового кадра меняйте действие, место и композицию. Блок внешности и стиля оставляйте одинаковым.

## F. Пример: новогоднее поздравление

    Use the attached approved character reference. Keep the same recognizable face, hairstyle, age impression, body proportions, outfit and visual style. The character stands beside a decorated New Year tree, smiling and holding one small wrapped present.
    
    Scene: cozy living room on a winter evening, warm lights, a few snowflakes visible through the window.
    
    Emotion: genuine cheerful surprise.
    
    Composition: medium full shot, character slightly left of center, tree visible on the right, clear space above the character for later editing.
    
    Lighting and mood: warm golden indoor light with cool blue winter light outside, festive and heartfelt.
    
    Aspect ratio: vertical 9:16.
    
    Show one clear moment, one person only, natural hands, readable face, consistent outfit, simple background details. No text, no subtitles, no logo, no extra gifts in the character's hands, no design changes.

## G. Пример: день рождения

    Use the attached approved character reference. Keep the same recognizable face, hairstyle, age impression, body proportions, outfit and visual style. The character smiles and makes a small celebratory gesture beside a birthday cake.
    
    Scene: bright, warmly decorated room with a few balloons and soft festive lights.
    
    Emotion: happy, affectionate and relaxed.
    
    Composition: medium shot, character and cake both clearly visible, leave clear space on one side for later editing.
    
    Lighting and mood: soft colorful party light, joyful and personal.
    
    Aspect ratio: vertical 9:16.
    
    Show one clear moment, one person only, natural hands, readable face, consistent outfit. No text on the cake, no captions, no logo, no extra people, no design changes.

## Дополнительный список ограничений

Если генератор поддерживает отдельный negative prompt, используйте этот список и адаптируйте под конкретный дефект:

    multiple people, duplicate character, collage, split screen, changed age, changed face, different hairstyle, different outfit, extra fingers, fused fingers, malformed hands, distorted eyes, asymmetrical face, unreadable text, watermark, logo

Если отдельного поля нет, добавьте только наиболее важные ограничения в конце основного промпта. Слишком длинные списки ограничений могут отвлечь генератор от главной задачи.

## Как поправлять результат

Давайте конкретную правку за один раз. Например: “Keep the same face and hairstyle; make the glasses round and thin like the reference.” Затем прикладывайте утверждённый референс снова.

Для проверки узнаваемости сначала корректируйте лицо и волосы. После этого переходите к одежде, ракурсам, позам и сценам. Так проще понять, какая правка помогла.
