# MIT Athena Server Files

Files from Ashar Farooq's personal MIT Athena account: a small landing page served from the Athena web directory, plus coursework and lab files from MIT 6.033 (Computer Systems Engineering).

## Contents

- **Landing page**: `index.html` and `styles.css`. A Bootstrap 4 page with a scrolling name header, color-cycling CSS animations, and a "Connect" section of profile links. `resume.pdf` is a resume.
- **`ethersim/`**: Go program that simulates an old-style, half-duplex Ethernet link, including exponential backoff and checksumming/voluntary packet corruption. Run `-s` to start the emulated medium and `-c [ID]` to attach nodes. See `ethersim/README.txt`.
- **`mapreduce/`**: single-machine, multi-process MapReduce in Python (`multiprocessing.Pool`), with a WordCount example over `warandpeace.txt`.
- **`wal-sys.py`**, **`LOG`**, **`DB`**: a write-ahead-log transaction system (Python 2) with redo/undo recovery and checkpoints; `LOG` and `DB` are its log and account-balance store.
- **`h6.pl`**: Perl setup script for 6.033 hands-on 6 (installs APSW and launches two tmux terminals).
- **`6.033/`**, **`Desktop/`**, **`welcome`**, **`tcsh`**: hands-on scratch files and default Athena home-directory files (XDG desktop links, the Athena welcome text).

## Running

ethersim (Go 1.27.5 per `go.mod`):

```bash
cd ethersim
make            # gofmt, then go build -race -o ethersim
./ethersim      # prints usage
```

MapReduce word count (Python 3):

```bash
cd mapreduce
python3 mapreduce.py -m 2 -r 2 warandpeace.txt   # -m map tasks, -r reduce tasks, -c simulate crashes
```

Write-ahead log (Python 2 only):

```bash
python2 wal-sys.py [-reset] [-redo|-undo]
```

The landing page is static: open `index.html` in a browser.
