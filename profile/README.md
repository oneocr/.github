<p align="center">
  <img src="https://oneocr.github.io/assets/mark.svg" width="96" height="96" alt="oneocr">
</p>

<h1 align="center">oneocr</h1>

<p align="center">
  The OCR engine of Windows 11, from Java: through its DLL, or without it, about twice as fast, on Windows and Linux. And a command line tool built on it.
</p>

<p align="center">
  <a href="https://oneocr.github.io/">Website</a> ·
  <a href="https://oneocr.github.io/demo/sample-page.oneocr.xhtml">Live output</a> ·
  <a href="https://github.com/oneocr/cli">The <code>1ocr</code> command</a>
</p>

---

The Windows 11 Snipping Tool carries an undocumented ~50 MB Microsoft OCR model called OneOCR. It is fast, it is already on the machine, and it reads Latin, Devanagari and Tamil well. It has no public API.

These repositories use it from Java in two ways. **[onnx](https://github.com/oneocr/onnx)** runs the same models without the DLL, on kernels of its own. **[api](https://github.com/oneocr/api)** binds the DLL through the Foreign Function & Memory API. On top of both sits a command line tool that reads images, PDFs and whole folders, and writes text, JSON, SVG and a browser-renderable semantic XHTML that keeps every word's bounding box and confidence.

## Compared with the DLL

| | oneocr.dll | [onnx](https://github.com/oneocr/onnx) |
| --- | --- | --- |
| 14 languages, 82,201 characters: wrong | 0.151 % | **0.146 %** |
| Sloped, blurred, noisy, tiny print, 39,833 characters: wrong | 0.148 % | **0.088 %** |
| Old scanned forms (FUNSD), 8,726 words: found | **93.2 %** | 93.0 % |
| Time a page, languages | 2604 ms | **1017 ms** |
| Runs on | Windows 11 | Windows, Linux; the plain ONNX path elsewhere |

As good or better on clean and spoiled print, level in the words found on old, dirty forms with a little more stray text, and about twice as fast. All figures, with memory and the way they were taken, are [in its README](https://github.com/oneocr/onnx#compared-with-oneocrdll). We know of no other open implementation outside the DLL that comes close to it; if you do, tell us and we will measure it too.

The work rests on the reverse-engineering of [b1tg/win11-oneocr](https://github.com/b1tg/win11-oneocr) and others.

## Repositories

| Repository | Maven artifact | What it is |
| --- | --- | --- |
| [**onnx**](https://github.com/oneocr/onnx) | `io.github.oneocr:oneocr-onnx` | The engine without the DLL: Windows, Linux and wherever ONNX Runtime runs |
| [**modelex**](https://github.com/oneocr/modelex) | `io.github.oneocr:oneocr-modelex` | Takes the models out of your own Windows 11, once |
| [**cli**](https://github.com/oneocr/cli) | `io.github.oneocr:oneocr-cli` | The `1ocr` command — images, PDFs, folders, and the layout-aware export |
| [**api**](https://github.com/oneocr/api) | `io.github.oneocr:oneocr-api` | The FFM binding to `oneocr.dll`. Use this to build your own tool |
| [**tesseract**](https://github.com/oneocr/tesseract) | `io.github.oneocr:oneocr-tesseract` | Optional Tesseract 5 second pass, for the scripts OneOCR cannot read |
| [**xhtml_controls_js**](https://github.com/oneocr/xhtml_controls_js) | `io.github.oneocr:oneocr-xhtml_controls_js` | The viewer controls for that XHTML, written in Java and compiled to JS by TeaVM |
| [**semantic_xhtml**](https://github.com/oneocr/semantic_xhtml) | — | The CSS and JS every generated document links, served over GitHub Pages |

## Quick start

```bash
1ocr page.png                     # txt, json, svg and semantic xhtml beside the input
1ocr pdf order.pdf --layout       # every page, plus a layout-aware text and html export
1ocr folder ./scans -r            # a whole tree, resumable
1ocr layout order.pdf.oneocr.xhtml   # re-render from saved boxes, no second OCR pass
```

Needs JDK 25 for the fast kernels; 22 is enough for the rest. Without the models of `modelex` the command uses the DLL, and that needs Windows 11.

## Two things worth knowing

**The native libraries are not distributed here.** `oneocr.dll`, `oneocr.onemodel`, `onnxruntime.dll` and `opencv_world*.dll` are Microsoft components that ship with Windows. Take them from your own installation and drop them in `api/src/main/resources/natives/`.

**Line order is not reading order.** The engines report lines row by row, so a cause title set in two columns comes out interleaved. `--layout` recovers the real structure by recursive X-Y cutting over the line boxes and writes a parallel text and HTML rendering. On a real 83-page court notice it rejoined 145 orphaned fragments and unscrambled the table of contents.

## Status

The engine runs on Windows and Linux. The command line tool is published for Windows.
