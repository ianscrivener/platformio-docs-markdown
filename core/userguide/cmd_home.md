<!-- Copyright (c) 2014-present PlatformIO <contact@platformio.org>
Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at
   http://www.apache.org/licenses/LICENSE-2.0
Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License. -->

<a id="cmd-home"></a>

# pio home

Helper command for [PlatformIO Home](../../home/index.md#piohome).

> ##### Contents
> 
> * [pio home](#pio-home)
>   * [Usage](#usage)
>   * [Description](#description)
>   * [Options](#options)
>   * [Examples](#examples)

## Usage

```bash
pio home
```

## Description

Launch [PlatformIO Home](../../home/index.md#piohome) Web-server.

## Options

### --port

Web-server HTTP port, default is `8008`.

### --host

Web-server HTTP host, default is `127.0.0.1`.
You can open PlatformIO Home for inbound connections using host `0.0.0.0`.

### --no-open

Do not automatically open PlatformIO Home in a system Web-browser.

### --shutdown-timeout

Automatically shutdown server on timeout (in seconds) when no clients are connected.
Default is `0` which means never auto shutdown.

### --session-id

A unique session identifier to keep PlatformIO Home isolated from other instances and
protect from 3rd party access.

#### WARNING
If a unique session ID is not specified (default mode), PlatformIO Home will be
accessible by any user from your machine using if he knows `--host` and `--port`.

## Examples

```default
> pio home

  ___I_
 /\-_--\   PlatformIO Home
/  \_-__\
|[]| [] |  http://127.0.0.1:8008
|__|____|_______________________

Open PlatformIO Home in your browser by this URL => http://127.0.0.1:8008
PlatformIO Home has been started. Press Ctrl+C to shutdown.
```
