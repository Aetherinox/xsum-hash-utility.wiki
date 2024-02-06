<p align="center"><img src="https://raw.githubusercontent.com/Aetherinox/xsum-hash-utility/main/Docs/images/banner.png" width="860"></p>
<h1 align="center"><b>Cheatsheet</b></h1>

<div align="center">

![Version](https://img.shields.io/github/v/tag/Aetherinox/xsum-shahash-utility?logo=GitHub&label=version&color=ba5225) ![Downloads](https://img.shields.io/github/downloads/Aetherinox/xsum-shahash-utility/total) ![Repo Size](https://img.shields.io/github/repo-size/Aetherinox/xsum-shahash-utility?label=size&color=59702a) ![Last Commit)](https://img.shields.io/github/last-commit/Aetherinox/xsum-shahash-utility?color=b43bcc) [![Hits](https://hits.seeyoufarm.com/api/count/incr/badge.svg?url=https%3A%2F%2Fgithub.com%2FAetherinox%2Fxsum-hash-utility&count_bg=%2379C83D&title_bg=%23555555&icon=&icon_color=%23E7E7E7&title=views&edge_flat=false)](https://hits.seeyoufarm.com)

</div>

<br />

---

<br />

- [General](#general)
  - [Help](#help)
  - [List Ignored Files](#list-ignored-files)
  - [List GPG Keys](#list-gpg-keys)
  - [Diagnostics](#diagnostics)
- [Generate](#generate)
  - [Current directory - default algorithm](#current-directory---default-algorithm)
  - [Current directory - specific algorithm](#current-directory---specific-algorithm)
  - [Specific directory - default algorithm](#specific-directory---default-algorithm)
  - [Specific directory - specific algorithm](#specific-directory---specific-algorithm)
  - [Lowercase hashes instead of uppercase](#lowercase-hashes-instead-of-uppercase)
  - [Show progress during generation](#show-progress-during-generation)
  - [Clear console before generating](#clear-console-before-generating)
  - [Exclude specific file from generated hash digest](#exclude-specific-file-from-generated-hash-digest)
  - [Log progress to file (append)](#log-progress-to-file-append)
  - [Log progress to file (overwrite)](#log-progress-to-file-overwrite)
  - [Copy hash to clipboard](#copy-hash-to-clipboard)
  - [Combo Example](#combo-example)

<br />

---

<br />

<br />

# General
Overall generic commands that preform various tasks

<br />

## Help
Displas help, command list, and examples

```shell
xsum --help
xsum -h
xsum /?
xsum ?
```

<br />

## List Ignored Files
Will display a list of default files ignored during hash digest generation.

```shell
xsum --ignores
```

<br />

## List GPG Keys
Displays a list of all the GPG keys on your system.

```shell
xsum --list-keys
```

<br />

## Diagnostics
Lists various diagnostic properties including:
- Path to executable
- Registered ignores
- Registered algorithms
- GPG status

```shell
xsum --diag
```

<br />

---

<br />

# Generate
The following are a list of examples for generating a new hash digest. Some commands have multiple ways of executing them.

<br />

## Current directory - default algorithm
Generate a hash digest in the current directory with the default algorithm `SHA256`


```shell
xsum --generate
xsum -g
```

<br />

## Current directory - specific algorithm
Generate a hash digest in the current directory with a specific algorithm

```shell
xsum --generate --algo <ALGORITHM>
xsum -g -a <ALGORITHM>
```

<br />

## Specific directory - default algorithm
Generate a hash digest in a specific directory elsewhere on your system using default algorithm `SHA256`

```shell
xsum --generate "X:\Path\To\Folder\Or\File"
xsum --generate --target "X:\Path\To\Folder\Or\File"
xsum -g -t "X:\Path\To\Folder\Or\File"
```

<br />

## Specific directory - specific algorithm
Generate a hash digest in a specific directory with a specific algorithm

```shell
xsum --generate "X:\Path\To\Folder\Or\File" --algo <ALGORITHM>
xsum --generate --target "X:\Path\To\Folder\Or\File" --algo <ALGORITHM>
xsum -g -t "X:\Path\To\Folder\Or\File" -a <ALGORITHM>
```

<br />

## Lowercase hashes instead of uppercase
Generate a hash digest and use lowercase characters instead of uppercase.

| Setting | Example |
| --- | --- |
| `Default` | `1D3EF8698281E7CF7371D1554AFEF5872B39F96C26DA772210A33DA041BA1183` |
| `Lowercase` | `1d3ef8698281e7cf7371d1554afef5872b39f96c26da772210a33da041ba1183` |

<br />

```shell
xsum --generate "X:\Path\To\Folder\Or\File" --algo <ALGORITHM> --lowercase
xsum -g "X:\Path\To\Folder\Or\File" -a <ALGORITHM> -l
```

<br />

## Show progress during generation
Generate a hash digest and displays each step of the process in your console.

```shell
xsum --generate "X:\Path\To\Folder\Or\File" --algo <ALGORITHM> --progress
xsum -g "X:\Path\To\Folder\Or\File" -a <ALGORITHM> -p
```

<br />

## Clear console before generating
Generate a hash digest but wipe the console clear before it begins

```shell
xsum --generate "X:\Path\To\Folder\Or\File" --algo <ALGORITHM> --clear
xsum -g "X:\Path\To\Folder\Or\File" -a <ALGORITHM> -cl
```

<br />

## Exclude specific file from generated hash digest
Generate a hash digest but ignore a certain file which will not be included in the digest's list of files. The following command will exclude the file `myfile.txt` and ANY file which ends with `.dll`.

```shell
xsum --generate "X:\Path\To\Folder\Or\File" --algo <ALGORITHM> --exclude myfile.txt --exclude *.dll
xsum -g "X:\Path\To\Folder\Or\File" -a <ALGORITHM> -e myfile.txt -e *.dll
```

<br />

## Log progress to file (append)
Generate a hash digest and log each step to a specified log file. If the log file does not exist, it will be created. If the file already exists, the new log entries will be added to the bottom of the existing log file.

```shell
xsum --generate "X:\Path\To\Folder\Or\File" --algo <ALGORITHM> --output mylog.txt
xsum -g "X:\Path\To\Folder\Or\File" -a <ALGORITHM> -o mylog.txt
```

<br />

## Log progress to file (overwrite)
Generate a hash digest and log each step to a specified log file. If the log file does not exist, it will be created. If the file already exists, everything in the log file will be deleted and a fresh log will be written to.

```shell
xsum --generate "X:\Path\To\Folder\Or\File" --algo <ALGORITHM> --output mylog.txt --overwrite
xsum -g "X:\Path\To\Folder\Or\File" -a <ALGORITHM> -o mylog.txt -w
```

<br />

## Copy hash to clipboard
Generate a hash digest, if the target files are a folder or string, the generated hash will be copied to your Windows clipboard. If the target is a list of files, the "sum" of all the files will be turned into a single hash.

```shell
xsum --generate "X:\Path\To\Folder\Or\File" --algo <ALGORITHM> --clipboard
xsum -g "X:\Path\To\Folder\Or\File" -a <ALGORITHM> -c
```

<br />

## Combo Example
Generate a hash digest. The example below shows how to structure a command using many of the commands available.
- Generate hash
- Use specific algorithm
- Clear console before executing
- Show progress
- Log progress to file `mylog.txt`
  - Overwrite anything currently in log file
- Copy resulting hash to clipboard

```shell
xsum --generate "X:\Path\To\Folder\Or\File" --algo <ALGORITHM> --clear --progress --output mylog.txt --overwrite --clipboard
xsum -g "X:\Path\To\Folder\Or\File" -a <ALGORITHM> -cl -p -o mylog.txt -w --c
```