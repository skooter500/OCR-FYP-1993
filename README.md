# Musical OCR System (1993)

My final year project from 1993, written at DIT Kevin Street. It reads a scanned image of sheet music, works out the notes, writes them to a text file and plays them through the PC speaker. It is written in Borland C++ for MS-DOS.

## Run it in your browser

[![The program tracing a line of sheet music. Click to run it in DOSBox.](images/run.png)](https://skooter500.github.io/OCR-FYP-1993/)

**[Run the original 1993 program in DOSBox](https://skooter500.github.io/OCR-FYP-1993/)**. There is nothing to install. GitHub doesn't allow programs to run inside a README, so it opens on its own page.

1. Press the play button, then click the DOS screen so it receives your keys.
2. Choose **Use graphics** with the arrow keys and <kbd>Enter</kbd>.
3. For the input file, type `1` and press <kbd>Enter</kbd>. Press any key once the image has loaded.
4. For the output file, type a name such as `OUT` and press <kbd>Enter</kbd>.
5. Press any key to step through each stage of the analysis.
6. At the end, choose **Play** to hear the tune.

Leave the extensions off both file names. The program adds `.PCX` and `.MUS` itself.

### Sample images

| Input | Contents |
|-------|----------|
| `1`, `2`, `7` | Three bars, two bars and three bars of music |
| `3` | Two staves in one image |
| `4`, `5` | The same music, clean and with specks of noise |
| `6` | Includes a sharp the program can't classify, reported as `[UNKNOWN]` |
| `8` | A doodle with no staves, which is rejected with an error |
| `9` | Too wide for the graphics display, so the program switches to text |

## How it works

1. **Load:** decode the 1-bit PCX image into memory.
2. **Find the stave:** trace the perimeter of each connected shape. Shapes with a very small perimeter are skipped as noise.
3. **Find the stave lines:** count the black pixels in each row. The five stave lines show up as peaks.
4. **Find the symbols:** count the black pixels in each column. Peaks above the level of the stave lines mark notes, bar lines and clefs.
5. **Classify each symbol:** width separates bar lines, clefs and pairs of quavers from single notes. The number of black pixels in the note head separates crotchets from minims.
6. **Find the pitch:** compare the position of the note head with the stave lines.

![Vertical density map, with the detected symbols marked in red](images/density.png)

This is the result for sample `1`:

![Results screen listing the recognised notes](images/results.png)

### Limitations

It recognises treble clef notes from low D to high G, as crotchets, minims and pairs of quavers. It does not handle rests, dotted notes, key signatures or accidentals, and each stave must be close to level. In the output, crotchet and minim are spelled `CROCHET` and `MINUM`, as they were in 1993.

## Run it locally

With [DOSBox](https://www.dosbox.com/) installed:

```sh
git clone https://github.com/skooter500/OCR-FYP-1993.git
cd OCR-FYP-1993
dosbox project/OCR.EXE
```

To run the browser version locally, start `python3 -m http.server` in the repository root and open <http://localhost:8000>.

## Source code

| File | Contents |
|------|----------|
| [OCR.CPP](project/OCR.CPP) | Main program, graphics setup and PC speaker playback |
| [BITMAP.CPP](project/BITMAP.CPP), [BITMAP.H](project/BITMAP.H) | PCX loading, perimeter tracing, density maps and classification |
| [DOSWINDO.CPP](project/DOSWINDO.CPP), [DEFS.H](project/DEFS.H) | Text-mode windows, menus and input |
| [OCR.PRJ](project/OCR.PRJ), [OCR.IDE](project/OCR.IDE) | Borland C++ project files |
| [OCR.EXE](project/OCR.EXE) | The original build |
| [index.html](index.html) | The browser version, which uses [js-dos](https://js-dos.com/) |

The `project` folder is kept as it was, so it also holds a few unrelated files from the time.
