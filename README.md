# Voice UI Motion Studio

Design the motion of a voice assistant UI in your browser: the glow in an input bar that shows the assistant is listening, thinking or speaking. Tune each state, try it on your own design, and export a motion spec for whoever builds it.

**Open the studio: https://eziviszz.github.io/voice-ui-motion-studio/**

![An uploaded glow moving inside an input bar in the Assistant Speaking state](docs/demo.gif)

It is one HTML file. There is nothing to install and no account. Your images and settings stay in your browser, and the page makes no network requests.

## What you can do

- Tune eight states: Connecting, Listening, User Speaking, Thinking, Assistant Speaking, Processing, Idle and Muted.
- Mix six motion layers per state: breathing, horizontal flow, organic wave, rhythmic pulse, loading sweep and fluid turbulence.
- Use the built-in glow, or upload the graphic you want to animate. SVG works best; PNG, WebP and JPG also work.
- Upload a picture of your own UI as the background, then drag the layer on the preview to place it.
- Compare the motion against a static frame and watch the motion signals while you tune.
- Export a written motion specification with the formulas, for one state or all of them, or download it as JSON.
- Switch the interface between English and Chinese.

![The studio with the built-in sample: the state bar and the live preview on the left, controls on the right](docs/overview.png)

## How to use it

1. Open the link above, or download `index.html` and open it in a browser. It also works offline.
2. Pick a state in the bar above the preview and move the sliders on the right. The preview updates as you go.
3. To try it on your own design, open Stage setup and upload a background image and a motion graphic. You can also drop a file onto either row.
4. Click the Adjust placement icon at the end of that bar and drag the layer where it belongs. The handles resize it, Shift keeps the proportions, and the arrow keys move it one pixel at a time.
5. Click Export all states, or Copy this state for just one, and hand the text or the JSON to the person who builds the real thing.

![Placing an uploaded graphic on an uploaded background](docs/custom-stage.png)

## Example files

If you have nothing at hand, download these two files and upload them in Stage setup:

- [`examples/input-bar.png`](examples/input-bar.png): a plain input bar to use as the background image.
- [`examples/glow.svg`](examples/glow.svg): a soft gradient glow to use as the motion graphic.

## How the motion works

Everything is driven by time. There is no microphone input, so the result is the same on every machine.

The built-in glow is seven soft gradient fields along the bottom of the layer. An uploaded graphic is stretched to its layer box and warped column by column: for each column, the horizontal offset, the vertical scale and the opacity are functions of position and time. Each motion layer adds its own term to those three values, and the weight sliders set how much. The exported specification spells out the formulas and the values for each state.

## Good to know

- The motion layer is drawn on top of the background image, so it covers any text in that area of your picture.
- Uploaded files are limited to 20 MB each. They are saved in the browser's local storage; if a file is too large for that, it stays for the current session only.
- The exported specification is always in English.
- Built and tested in Chrome. It uses only the standard canvas and DOM, so other current browsers should work. Please open an issue if something looks off.

## License

[MIT](LICENSE)

## 中文

Voice UI Motion Studio 是一个在浏览器里设计语音助手界面动效的小工具，比如输入框里那条表示正在听、正在想、正在说的光。

打开上面的链接就能用，也可以下载 `index.html` 直接用浏览器打开。它只有一个文件，不用安装，不用登录，图片和设置只保存在你自己的浏览器里。

可以按八个状态分别调整，每个状态混合六种动效层。可以用内置的光效，也可以上传自己的背景图和想要动起来的图形（推荐 SVG），在预览上拖动摆放，最后导出一份带公式的文字版动效规格或 JSON。界面支持中英文切换。

没有素材的话，可以先下载 `examples` 文件夹里的两个示例文件来试。
