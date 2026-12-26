# Pelican Bike

**He could fly. He brought a bike.** Six little animations, each in a single HTML file.

[Download all six rides](https://github.com/supermeipork/pelican-bike/archive/refs/heads/main.zip), unzip and open any HTML file in your browser. Click a scene below to read its source.

<p align="center">
  <a href="pelican-bicycle.html" title="Country road · HTML source"><picture><source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdelivr.net/gh/supermeipork/pelican-bike@2fddfd576539833bd7868227d8f1ce7670a6938f/docs/gallery/still/bicycle.svg"><img width="49%" src="https://cdn.jsdelivr.net/gh/supermeipork/pelican-bike@2fddfd576539833bd7868227d8f1ce7670a6938f/docs/gallery/bicycle.svg" alt="Country road. A pelican in a coral helmet rides a teal bicycle past trees and poppies."></picture></a> <a href="pelican-mountain-ride.html" title="Mountain pass · HTML source"><picture><source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdelivr.net/gh/supermeipork/pelican-bike@2fddfd576539833bd7868227d8f1ce7670a6938f/docs/gallery/still/mountain-ride.svg"><img width="49%" src="https://cdn.jsdelivr.net/gh/supermeipork/pelican-bike@2fddfd576539833bd7868227d8f1ce7670a6938f/docs/gallery/mountain-ride.svg" alt="Mountain pass. A red scarf flutters against the mountains as a pelican cycles along a dirt road."></picture></a><br>
  <a href="pelican-coastal-ride.html" title="Coast road · HTML source"><picture><source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdelivr.net/gh/supermeipork/pelican-bike@2fddfd576539833bd7868227d8f1ce7670a6938f/docs/gallery/still/coastal-ride.svg"><img width="49%" src="https://cdn.jsdelivr.net/gh/supermeipork/pelican-bike@2fddfd576539833bd7868227d8f1ce7670a6938f/docs/gallery/coastal-ride.svg" alt="Coast road. A long-necked pelican on a red bike follows the edge of the sea."></picture></a> <a href="pelican-seaside-spin.html" title="Lighthouse · HTML source"><picture><source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdelivr.net/gh/supermeipork/pelican-bike@2fddfd576539833bd7868227d8f1ce7670a6938f/docs/gallery/still/seaside-spin.svg"><img width="49%" src="https://cdn.jsdelivr.net/gh/supermeipork/pelican-bike@2fddfd576539833bd7868227d8f1ce7670a6938f/docs/gallery/seaside-spin.svg" alt="Lighthouse. A pelican passes sailboats and a lighthouse in the orange evening sun."></picture></a><br>
  <a href="pelican-bike.html" title="Shoreline · HTML source"><picture><source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdelivr.net/gh/supermeipork/pelican-bike@2fddfd576539833bd7868227d8f1ce7670a6938f/docs/gallery/still/bike.svg"><img width="49%" src="https://cdn.jsdelivr.net/gh/supermeipork/pelican-bike@2fddfd576539833bd7868227d8f1ce7670a6938f/docs/gallery/bike.svg" alt="Shoreline. A pelican cruises along the shore on a coral bicycle."></picture></a> <a href="pelican-ride.html" title="Rolling hills · HTML source"><picture><source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdelivr.net/gh/supermeipork/pelican-bike@2fddfd576539833bd7868227d8f1ce7670a6938f/docs/gallery/still/ride.svg"><img width="49%" src="https://cdn.jsdelivr.net/gh/supermeipork/pelican-bike@2fddfd576539833bd7868227d8f1ce7670a6938f/docs/gallery/ride.svg" alt="Rolling hills. A pelican with a red scarf pedals over a road framed by green hills."></picture></a>
</p>

## Where do the knees go?

Start with the [coast road](pelican-coastal-ride.html#L105-L118). A little trigonometry keeps the pedals on opposite sides of a circle. Each foot follows a pedal.

The [country road](pelican-bicycle.html#L791-L825) adds a constraint. If the thigh and shin keep their lengths, the knee has to sit where two circles meet. Draw one around the hip and one around the ankle, then pick the intersection in front of the rider.

- In the [lighthouse scene](pelican-seaside-spin.html#L215-L233), the grass moves 63 times as fast as the clouds. That difference gives the road depth.
- In the [rolling hills](pelican-ride.html#L237-L269), SVG itself draws the pedal stroke with `animate` and `animateTransform`.

The [gallery previews](docs/gallery) use SVG and CSS. The original HTML files run offline and respect reduced motion. The mountain and lighthouse scenes also have pause buttons.

<details>
<summary>中文 · 怎么看这六段骑行动画</summary>

点击上方任一幅画就能查看源码。[下载合集](https://github.com/supermeipork/pelican-bike/archive/refs/heads/main.zip)后解压，双击任意 HTML 文件即可离线播放。山路和灯塔两幅可以手动暂停。

想看鹈鹕的膝盖怎么跟着脚踏板走，可以先读[海岸公路的十几行代码](pelican-coastal-ride.html#L105-L118)，再看[乡间公路的两圆求交](pelican-bicycle.html#L791-L825)。一个圆以髋关节为圆心，另一个以脚踝为圆心，朝前的那个交点就是膝盖。

</details>

[There’s a seventh ride after dark.](https://github.com/supermeipork)
