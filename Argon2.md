Argon 2<p align="center"><img src="https://raw.githubusercontent.com/Aetherinox/xsum-hash-utility/main/Docs/images/banner.png" width="860"></p>
<h1 align="center"><b>Argon2</b></h1>

<div align="center">

![Version](https://img.shields.io/github/v/tag/Aetherinox/xsum-shahash-utility?logo=GitHub&label=version&color=ba5225) ![Downloads](https://img.shields.io/github/downloads/Aetherinox/xsum-shahash-utility/total) ![Repo Size](https://img.shields.io/github/repo-size/Aetherinox/xsum-shahash-utility?label=size&color=59702a) ![Last Commit)](https://img.shields.io/github/last-commit/Aetherinox/xsum-shahash-utility?color=b43bcc) [![Hits](https://hits.seeyoufarm.com/api/count/incr/badge.svg?url=https%3A%2F%2Fgithub.com%2FAetherinox%2Fxsum-hash-utility&count_bg=%2379C83D&title_bg=%23555555&icon=&icon_color=%23E7E7E7&title=views&edge_flat=false)](https://hits.seeyoufarm.com)

</div>

<br />

---

<br />

- [About](#about)
  - [Cryptographic Hash Functions](#cryptographic-hash-functions)
  - [Key Derivation Functions](#key-derivation-functions)
- [Hashing Strings](#hashing-strings)
- [Using Argon2](#using-argon2)
  - [Additional Parameters](#additional-parameters)
    - [Memory](#memory)
    - [Hash Length](#hash-length)
    - [Salt](#salt)
    - [Iterations](#iterations)
    - [Threads / Parallelism](#threads--parallelism)

<br />

---

<br />

# About
xSum's primary intended purpose is to create an application which includes a large variety of cryptographic hash functions in order to generate hash tables / digests for your released projects.

On top of xSum generating hash tables for your application, it also has the ability to hash strings. 

xSum has been designed to accept one of three types of input:
- File Location
- Folder Location
- String (Text)

<br />

If xSum detects your input as a string which is not a valid folder or file, it will output the hash associated to that string.

Hashing functions such as SHA, CRC, Blake, and MD5 are known as **Cryptographic Hash Functions**. These are checksums which protect against malicious changes to a file.

Argon2 on the other hand is known as a **Key Derivation Function**, which is a memory-hard password hashing function that can be used to hash passwords for credential storage, key derivation, or other applications. 

Argon2 has become popular thanks to programs like [KeePassXC](https://keepassxc.org/) and [Bitwarden](https://bitwarden.com/), which are popular Password Managers. Argon2 belongs in the same category as [PBKDF2](https://en.wikipedia.org/wiki/PBKDF2) and [Scrypt](https://en.wikipedia.org/wiki/Scrypt).

The following is a list of functions broken up by categories:

<br />

## Cryptographic Hash Functions
These are utilized by xSum to create hashes for files, folders, and strings which will be used to create a hash digest.

<br />

| Algorithm | Sizes |
| --- | --- |
| MD2, MD4, MD5 | |
| SHA-0 | |
| SHA-1 | |
| SHA-2 | 224, 256, 384, 512, 512-224, 512-256 |
| SHA-3 | 128, 224, 256, 384, 512 |
| GOST 34.11-94 |
| GOST R 34.11-2012 [Streebog] | 256, 512 |
| RIPEMD | 128, 256, 256, 320 |
| Blake2B | 160, 256, 384, 512 |
| Blake2S | 128, 160, 224, 256 |
| Blake2BP |
| Blake2SP |
| Blake3 |
| Keccak | 224, 256, 288, 384, 512 |

<br />

## Key Derivation Functions
These are used by xSum for string hashing only, not for creating file hash digests.

<br />

| Algorithm | Variants |
| --- | --- |
| PBKDF2 | |
| Argon2 | 2i, 2d, 2id |
| Scrypt |  |

<br />

---

<br />

# Hashing Strings
To perform a string hash, simply enter a string value in your command where you'd normally input a file or folder. After executing the command, xSum will ensure that no file or folder exists, and then switch over to **String Mode**.

<br />

<p align="center"><img style="width: 75%;text-align: center;border: 1px solid #353535;" src="images\argon\argon-1.png"></p>

<br />

---

<br />

# Using Argon2

To utilize Argon2 in the same fashion as explained above in the section [Hashing Strings](#hashing-strings), specify `--algo argon2` as your desired hash function.

For our example, we will run

```shell
xsum --generate "This is my string" --algo argon2
```

<br />

<p align="center"><img style="width: 75%;text-align: center;border: 1px solid #353535;" src="images\argon\argon-2.png"></p>

<br />

## Additional Parameters
There are numerous parameters you can specify when hashing a password with Argon2. The following is a summary of what makes up Argon2:

| Parameter | Abbrev. | Min / Max Size | Usage |
| --- | --- | --- | --- |
| Password | P | `0 -> 2^32 - 1` | Password or message to be hashed |
| Salt | S | `8 -> 2^32 - 1` | The salt to use with hashing password or message (recommend 16 bytes) |
| Parallelism | p | `1 -> 2^24 - 1` | Number of threads to use |
| Tag / Hash Length | T | `4 -> 2^32 - 1` | Desired length of returned hash |
| Memory Size | m | `8 -> 2^32 - 1` | Amount of memory in Kilobytes to use |
| Iterations | t | `1 -> 2^32 - 1` | Number of times to hash password or message |
| Secret | K | `0 -> 2^32 - 1` | Optional key |
| Associated Data | X | `0 -> 2^32 - 1` | Optional arbitrary data |

<br />

### Memory

There are additional parameters that you can specify to increase the security of hashing. One of the big features is `--memory`, which specifics in kilobytes, the memory cost of hashing. Argon2 uses a memory-hard approach, which requires a large amount of memory to compute the hash function. This makes it more difficult for attackers to use specialized hardware, such as GPUs or ASICs, to perform brute-force attacks against hashed passwords.

<br />

> [!WARNING] Memory Warning
> Do not set the memory to extremely high values. The larger the memory specified, the longer hashing takes.
> This application limits the memory to `4GB` (4194304 kb).

<br />

In the example below, we will specify 32 megabytes of memory.

<br />

```shell
xsum --generate "This is my string" --algo argon2 --memory 32768
```

<br />

<p align="center"><img style="width: 75%;text-align: center;border: 1px solid #353535;" src="images\argon\argon-3.png"></p>

<br />

### Hash Length
You can also specify the length of the hash to output by using `--length`. The length is the byte length of string P expressed as 32-bit integer. It must be a value between `4` to `2^(32)-1` (4294967295).

<br />

```shell
xsum --generate "This is my string" --algo argon2 --memory 32768 --length 4
```

<p align="center"><img style="width: 75%;text-align: center;border: 1px solid #353535;" src="images\argon\argon-4.png"></p>

<br />

```shell
xsum --generate "This is my string" --algo argon2 --memory 32768 --length 512
```

<p align="center"><img style="width: 75%;text-align: center;border: 1px solid #353535;" src="images\argon\argon-5.png"></p>

<br />

### Salt

In cryptography, a salt is random data fed as an additional input to a one-way function that hashes data, a password or passphrase. Salting helps defend against attacks that use precomputed tables (e.g. rainbow tables), by vastly growing the size of table needed for a successful attack.

To specify a salt:

<br />

```shell
xsum --generate "This is my string" --algo argon2 --length 128 --salt "My Random Salt Phrase"
```

<br />

<p align="center"><img style="width: 75%;text-align: center;border: 1px solid #353535;" src="images\argon\argon-6.png"></p>

<br />

### Iterations

The number of iterations over the memory. The execution time correlates linearly with this parameter. It allows you to increase the computational cost required to calculate one hash. The higher the number, the longer the hash will take to generate.

<br />

```shell
xsum --generate "This is my string" --algo argon2 --iterations 4
```

<br />

<p align="center"><img style="width: 75%;text-align: center;border: 1px solid #353535;" src="images\argon\argon-7.png"></p>

<br />

```shell
xsum --generate "This is my string" --algo argon2 --iterations 40
```

<br />

<p align="center"><img style="width: 75%;text-align: center;border: 1px solid #353535;" src="images\argon\argon-8.png"></p>

<br />

<p align="center"><img style="width: 75%;text-align: center;border: 1px solid #353535;" src="images\argon\argon-6.png"></p>

<br />

### Threads / Parallelism

Defines the number of independent threads to utilize when hashing.

```shell
xsum --generate "This is my string" --algo argon2 --threads 2
```

<br />

<p align="center"><img style="width: 75%;text-align: center;border: 1px solid #353535;" src="images\argon\argon-9.png"></p>