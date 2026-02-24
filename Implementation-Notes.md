Infrastructure idea from GPT:


> **Dev server up → AVD + Appium up**
> **Dev server down → everything shuts down**

Yes — you can do this reliably with a Metro integration, but you need to wire process lifecycle correctly.

Below is the production-safe way to do it.

---

# ✅ The Correct Architecture

Use **Metro config as a bootstrap trigger**, but:

* Spawn a child orchestrator process
* Keep it attached (not detached)
* Forward shutdown signals
* Kill the full process tree on exit

So the lifecycle becomes:

```
expo start
   ↓
Metro loads config
   ↓
withAutomation() runs
   ↓
spawn orchestrator (attached)
   ↓
orchestrator:
   - start headless AVD
   - wait for boot
   - start Appium
   - start bridge server
```

When Metro exits:

```
SIGINT → Metro exits
       → your hook receives signal
       → kill orchestrator
       → kill emulator + appium
```

---

# 🏗 Implementation Blueprint

## 1️⃣ metro.config.js (user side)

```js
const { withAutomation } = require('your-package/metro')

module.exports = withAutomation({})
```

---

## 2️⃣ Your Metro Wrapper

```js
// your-package/metro.js
const { spawn } = require('child_process')
const treeKill = require('tree-kill')

let orchestratorProcess = null

function startOrchestrator() {
  if (orchestratorProcess) return

  orchestratorProcess = spawn(
    'node',
    [require.resolve('./orchestrator')],
    {
      stdio: 'inherit'
    }
  )

  const cleanup = () => {
    if (orchestratorProcess) {
      treeKill(orchestratorProcess.pid)
      orchestratorProcess = null
    }
  }

  process.on('SIGINT', cleanup)
  process.on('SIGTERM', cleanup)
  process.on('exit', cleanup)
}

exports.withAutomation = function (config) {
  if (process.env.NODE_ENV === 'development') {
    startOrchestrator()
  }

  return config
}
```

Key points:

* Not detached
* Shares stdio
* Cleans up on exit
* Kills full process tree

---

# 🧠 Orchestrator Responsibilities

Your `orchestrator.js` should:

1. Start AVD headless
2. Wait for Android boot complete
3. Start Appium
4. Wait for Appium ready
5. Start your bridge server
6. Handle its own cleanup

Example structure:

```js
const { spawn } = require('child_process')

let emulator
let appium

async function start() {
  emulator = spawn('emulator', [
    '-avd',
    'YourDevice',
    '-no-window',
    '-no-audio'
  ])

  await waitForBoot()

  appium = spawn('appium', ['--port', '4723'])

  await waitForAppium()

  startBridgeServer()
}

function cleanup() {
  emulator?.kill()
  appium?.kill()
  process.exit()
}

process.on('SIGINT', cleanup)
process.on('SIGTERM', cleanup)

start()
```

---

# 🚨 Important Details You Should Not Skip

### 1️⃣ Detect If Emulator Already Running

Before spawning:

```bash
adb devices
```

If device exists → reuse instead of starting a second one.

---

### 2️⃣ Wait For Boot Properly

Poll:

```bash
adb shell getprop sys.boot_completed
```

Until it returns `1`.

If you skip this, Appium will fail intermittently.

---

### 3️⃣ Kill Emulator Correctly

Do not rely only on `.kill()`.

Use:

```bash
adb -s emulator-5554 emu kill
```

This is cleaner.

---

### 4️⃣ Handle Crashes

If Appium crashes:

* Restart it?
* Or kill entire automation layer?

Define that policy explicitly.

---

# 🧩 Why This Works Reliably

Because:

* Metro only runs in dev
* Metro exits on Ctrl+C
* You attach to Metro process
* Node signal handlers propagate
* You cleanly kill child processes

No native build pollution.
No production impact.
No Expo config plugin required.

---

# 🏁 Final Verdict

Yes — Metro config is the correct integration point for this.

Just treat it as:

> Lifecycle hook → spawn orchestrator → manage tree → clean shutdown

---

If you’d like, I can next give you:

* A battle-tested orchestrator template
* A resilient boot-wait implementation
* A multi-platform (Mac/Linux/CI) compatible approach
* Or a daemon-based alternative if you want faster dev restarts

What level of robustness are you aiming for — internal tool or production-grade open-source package?
