# 🐧 WSL2 + NVIDIA GPU Setup for TensorFlow

This repository provides a step-by-step guide to configuring **Windows Subsystem for Linux (WSL2)** with **NVIDIA CUDA** support for Deep Learning. This setup ensures that TensorFlow can communicate directly with your GPU for hardware acceleration.

---

## 📋 Prerequisites

Before starting, ensure your Windows environment meets these requirements:
* **NVIDIA Drivers:** Install the latest [NVIDIA Game Ready or Studio Drivers](https://www.nvidia.com/Download/index.aspx).
* **Windows Features:** 1. Search for "Turn Windows features on or off".
    2. Enable **Virtual Machine Platform** and **Windows Subsystem for Linux**.
    3. Restart your PC.

---

## 🛠 Step 1: Install & Update WSL

1. Open **PowerShell** as Administrator and run:
   ```bash
   wsl --install
   ```
2. Restart your computer if prompted.
3. Open the **Ubuntu** terminal from your Start Menu. Set your `<username>` and `<password>`. 
   > **Note:** Characters will not appear while typing the password; this is normal Linux behavior.
4. Update the internal Linux packages:
   ```bash
   sudo apt update && sudo apt upgrade -y
   ```

---

## 🏗 Step 2: System-Level CUDA Toolkit

Install the base toolkit that allows Ubuntu to talk to your Windows NVIDIA driver.

1. Install the toolkit:
   ```bash
   sudo apt install nvidia-cuda-toolkit -y
   ```
2. Verify the installation:
   ```bash
   nvcc --version
   ```

---

## 💻 Step 3: VS Code Integration (Highly Recommended)

To develop effectively within WSL:
1. Install the **WSL Extension** in your Windows VS Code.
2. Click the **Blue "><" Icon** in the bottom-left corner of VS Code.
3. Select **"Connect to WSL"**.
4. Open your project folder directly within the Linux environment (e.g., `/home/<username>/projects/`).

---

## 🐍 Step 4: Python Environment Setup

Avoid messing with the system Python by using a virtual environment.

1. Install the venv tool (replace `<python_version>` with your version, e.g., `3.10` or `3.12`):
   ```bash
   sudo apt install python<python_version>-venv -y
   ```
2. Create and activate your environment (replace `<venv_name>` with your preferred name, e.g., `tf_env`):
   ```bash
   python3 -m venv ~/<venv_name>
   source ~/<venv_name>/bin/activate
   ```

---

## 🚀 Step 5: Install TensorFlow

Install the specific version of TensorFlow that includes pre-packaged CUDA/cuDNN libraries.

```bash
pip install "tensorflow[and-cuda]==2.16.1"
```

---

## ⚙️ Step 6: Fix Library Paths (The "Deep" Config)

TensorFlow often fails to find its own NVIDIA libraries within a virtual environment. We fix this by modifying the environment's `activate` script.

1. Open the activation script in a terminal editor:
   ```bash
   nano $VIRTUAL_ENV/bin/activate
   ```
2. Scroll to the **bottom** and paste the following logic:
   ```bash
   # --- TENSORFLOW GPU PATHS ---
   export PY_VER=$(python -c "import sys; print(f'python{sys.version_info.major}.{sys.version_info.minor}')")
   export NV_DIR=$VIRTUAL_ENV/lib/$PY_VER/site-packages/nvidia

   export XLA_FLAGS=--xla_gpu_cuda_data_dir=$NV_DIR
   export OLD_LD_LIBRARY_PATH=$LD_LIBRARY_PATH
   export LD_LIBRARY_PATH=$NV_DIR/cudnn/lib:$NV_DIR/cublas/lib:$NV_DIR/cuda_runtime/lib:$NV_DIR/cuda_nvrtc/lib:$NV_DIR/cusparse/lib:$NV_DIR/cufft/lib:$NV_DIR/curand/lib:$NV_DIR/cusolver/lib:$NV_DIR/nccl/lib:$LD_LIBRARY_PATH
   ```
3. **Important:** Scroll up to find the `deactivate()` function. Add this clean-up code inside the function before the final `}`:
   ```bash
       if [ -n "$OLD_LD_LIBRARY_PATH" ] ; then
           export LD_LIBRARY_PATH="$OLD_LD_LIBRARY_PATH"
           unset OLD_LD_LIBRARY_PATH
       fi
       unset XLA_FLAGS
       unset PY_VER
       unset NV_DIR
   ```
4. **Save & Exit:** Press `Ctrl + O`, `Enter`, then `Ctrl + X`.

---

## ✅ Step 7: Verify GPU Detection

Reload the environment and run a check script:
```bash
source ~/<venv_name>/bin/activate
python3 -c "import tensorflow as tf; print('GPU Detected: ', tf.config.list_physical_devices('GPU'))"
```

---

## ⚠️ Potential Conflicts & Troubleshooting

### 1. "Missing libdevice" Error
If TensorFlow complains about `libdevice` during model training:
```bash
sudo mkdir -p /usr/local/cuda/nvvm/libdevice
sudo ln -s /usr/lib/cuda/nvvm/libdevice/libdevice.10.bc /usr/local/cuda/nvvm/libdevice/
```

### 2. Version Mismatch (Library Conflicts)
If you install a different version of TensorFlow (e.g., 2.17+), the internal NVIDIA package paths might change. 
* **Fix:** Ensure `pip install "tensorflow[and-cuda]"` is used rather than just `pip install tensorflow` to ensure the required `.so` files are inside your `site-packages`.
