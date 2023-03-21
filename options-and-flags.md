# Options and flags
These "commands" flagged with dashes are really useful for extend command functionalities.

## List
### IO management
#### `--input <file>` (`-i`)
Set input file.

**Example**
```sh
fftools gif -i input.mp4 output.gif
```

#### `--overwrite` (`-w`)
Overwrite an existing file. If not present, an error will be dropped.

**Example**
```sh
fftools gif -i input.mp4 existent_file.gif -w
```

### Media manipulation
#### `--from <timestamp>` (`-f`)
Set start timestamp.

**Example**
```sh
fftools trim -i video.mp4 --from 00:04:00 output.mp4
```

#### `--to <timestamp>` (`-t`)
Set end timestamp.

**Example**
```sh
fftools trim -i video.mp4 --to 00:32:00 output.mp4
```

#### `--scale <percent>` (`-s`)
Set media resolution. Value must be a percentage (< 100 reduce size, > 100 enlarges it).

**Example**
```sh
# Reduce size (-50%)
fftools free -i input.mp4 -s 50 output.mp4
```

#### `--fps <framerate>`
Set framerate.

**Example**
```sh
fftools free -i input.mp4 --fps 20 output.mp4
```

#### `--volume` (`-l`)
Set volume level. Value can be percentage or decibels
**Example**
```sh
# With percentage (-50%)
fftools free -i input.mp4 --volume 50 output.mp4

# With decibels (+10dB)
fftools free -i input.mp4 -l 10dB output.mp4
```

#### `--noaudio` (`-n`)
Silents input file.

**Example**
```sh
fftools free -i input.mp4 --noaudio output.mp4
```

#### `--notrim`
Avoid media trimming (useful for `trim` command)

**Example**
```sh
fftools trim -i audio.mp3 video.mp4 --notrim output.mp4
```

### Media codification
By default, FFtools adjust automatically if codification is needed. Anyway, if you need to override it, the next flags are available for that.

#### `--encode` (`-e`)
Forces codification.

- `--encode` enables aencode and vencode.
- `--aencode` forces to encode audio.
- `--vencode` forces to encode video.

**Examples**
```sh
# Encode video and audio
fftools trim -i video.mp4 --from 00:03:00 --encode output.mp4

# Only audio
fftools scale -i video.mp4 output.mp4 50 --aencode

# Only video
fftools volume -i video.mp4 output.mp4 --vencode
```

#### `--copy` (`-c`)
Forces stream copy. These flags can be overriden if a command/option/flag needs codification in order to avoid FFmpeg errors.
By default, copy is always implemented, so this flags doesn't have too much sense.

- `--copy` enables aencode and vencode.
- `--acopy` forces to copy audio.
- `--vcopy` forces to copy video.

**Examples**
```sh
# Encode video and audio
fftools trim -i video.mp4 --from 00:03:00 --copy output.mp4

# Only audio
fftools scale -i video.mp4 output.mp4 50 --acopy

# Only video
fftools volume -i video.mp4 output.mp4 --vcopy
```
*As I said before, these flags doesn't have too much sense.*

#### `--optimize` (`-o`)
Set TBN value. Explanation of TBN in [commands](commands) page.

**Example**
```sh
fftools free input.mp4 -o 5k output.mp4
```

### Miscellaneous
#### `--verbose` (`-V`)
Prints FFmpeg logs.

**Example**
```sh
fftools gif -i input.mp4 output.gif -V
```

#### `--help` (`-h`)
Prints help information.

**Example**
```sh
fftools -h
```

#### `--version` (`-v`)
Prints version.

**Example**
```sh
fftools -v
```





