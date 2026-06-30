# Custom Sounds & Audio Clipping Mod Guide for Comma 3X

This guide explains the exact modifications required to fix the audio clipping issues on the Comma 3X and add a fully integrated, client-side processed Custom Sounds Web Portal directly into the Openpilot UI.

## 1. Fixing the Software Volume Compression
**File:** `selfdrive/ui/soundd.py`

**The Problem:** The Comma 3X uses dynamic volume scaling that drops the volume to a whisper when the car is stationary, making custom sounds completely inaudible while parked. Furthermore, cranking the hardware amplifier gain (`0x1D`) causes the Comma to brownout and become unresponsive.
**The Fix:** We disabled the software volume compression by setting the minimum volume floor to 100%. 
* Change `MIN_VOLUME = 0.1` to `MIN_VOLUME = 1.0` 

## 2. The Client-Side Web Audio Portal
**File:** `selfdrive/ui/custom_sounds_server.py`

**The Problem:** The Comma 3X ships with a highly stripped-down version of `ffmpeg` to save space. It literally lacks the codecs required to read `.wav` files or apply audio filters. If you try to process audio on the device, it crashes.
**The Fix:** We completely rewrote the Python web server to offload the heavy lifting to the user's web browser using the HTML5 Web Audio API. 
* The user can select *any* audio format (MP3, WAV, FLAC).
* The browser instantly applies a **2500Hz Low-Pass Filter** (to remove harsh clipping frequencies).
* The browser applies a **-5dB volume reduction** (to prevent the tiny speaker from blowing out).
* The browser resamples the audio to exactly **48000Hz, Mono, 16-bit PCM WAV**.
* The perfectly formatted binary bytes are then uploaded to the Comma, completely bypassing the need for `ffmpeg`.

## 3. The Comma 3X Hardware Override Hack
**File:** `selfdrive/ui/custom_sounds_server.py` (Upload Route)

**The Problem:** Even if you upload a perfect `engage.wav` file, the Comma 3X will completely ignore it. The Openpilot developers added a secret hardware override: if the device is a Comma 3X (internal codename `"tizi"`), the software aggressively forces it to play `engage_tizi.wav` and `disengage_tizi.wav` instead.
**The Fix:** We added a block of logic to the web server's `/upload` endpoint. Whenever a user uploads an "Engage" or "Disengage" sound, the Python script automatically duplicates the file and overwrites **both** the standard `.wav` file and the secret `_tizi.wav` variant simultaneously.

## 4. Integrating the UI Toggle
**Files:** `selfdrive/ui/layouts/settings/nap.py` and `system/manager/process_config.py`

**The Problem:** We wanted a simple toggle switch in the UI to turn the web server on and off, rather than having it run 24/7. However, Openpilot's settings database is strictly compiled in C++. You cannot invent new setting keys (like `"CustomSoundsServerEnabled"`) on the fly without running a massive 15-minute code recompilation, otherwise the system panics and brick-loops on the comma logo.
**The Fix:** We hijacked an unused, pre-compiled internal key (`RecordAudioFeedback`) to store our state. 
* **In the UI (`nap.py`):** We added a toggle to the Advanced section that displays as "Custom Sounds Web Server" but secretly writes to the `RecordAudioFeedback` key.
* **In the Manager (`process_config.py`):** We added a dynamic start condition:
  ```python
  def custom_sounds_server_enabled(started: bool, params: Params, CP: car.CarParams) -> bool:
    return params.get_bool("RecordAudioFeedback")
  ```
* Finally, we registered the server into the daemon list:
  ```python
  PythonProcess("custom_sounds_server", "selfdrive.ui.custom_sounds_server", custom_sounds_server_enabled),
  ```

Because it is fully integrated into `manager.py`, Openpilot officially treats the web portal as a native system service. It instantly shuts down if the toggle is disabled, spins up when enabled, and automatically resurrects itself if it crashes!
