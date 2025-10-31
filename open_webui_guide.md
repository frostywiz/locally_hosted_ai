
# Local AI Assistant Guide

This guide provides a complete set of instructions on how to set up and run your local AI assistant with Open WebUI, Ollama, and ComfyUI.

---

## Section 1: First-Time Setup

These are the steps to get everything set up for the first time.

**1. Install Docker Desktop for Windows**

*   Download and install Docker Desktop from the official website.

**2. Set up WSL (Ubuntu)**

*   Ensure you have WSL installed on your Windows machine, preferably with the Ubuntu distribution.

**3. Clone the ComfyUI Repository**

*   Open your WSL Ubuntu terminal and run:
    ```bash
    git clone https://github.com/comfyanonymous/ComfyUI.git
    ```

**4. Install ComfyUI Dependencies**

*   In your WSL terminal, run the following commands to create a virtual environment and install the necessary packages:
    ```bash
    sudo apt install python3.12-venv
    python3 -m venv /home/cfrost/local-ai-project/ComfyUI/venv
    source /home/cfrost/local-ai-project/ComfyUI/venv/bin/activate
    pip install -r /home/cfrost/local-ai-project/ComfyUI/requirements.txt
    ```

**5. Download the Stable Diffusion Model**

*   In your WSL terminal, run:
    ```bash
    wget -O /home/cfrost/local-ai-project/ComfyUI/models/checkpoints/v1-5-pruned-emaonly.ckpt https://huggingface.co/runwayml/stable-diffusion-v1-5/resolve/main/v1-5-pruned-emaonly.ckpt
    ```

**6. Run Open WebUI for the First Time**

*   In a Windows CMD or PowerShell, run the following command to start Open WebUI. This will also create the persistent volume for your data.
    ```bash
    docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -e "ENABLE_IMAGE_GENERATION=True" -e "IMAGE_GENERATION_ENGINE=comfyui" -e "COMFYUI_BASE_URL=http://host.docker.internal:8188/" -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:main
    ```

**7. Configure Image Generation in Open WebUI**

*   Go to `http://localhost:3000` and create your admin account.
*   Navigate to the **Admin Panel** -> **Settings** -> **Image Generation**.
*   Under **"ComfyUI Workflow Nodes"**, find the **"Prompt*"** text.
*   In the **"Node Ids"** field next to it, enter the number **`6`**.
*   Save the settings.

---

## Section 2: How to Run Your Local AI Assistant (Each Time)

**Step 1: Start the Ollama Server**

*   In a Windows CMD or PowerShell, run:
    ```bash
    ollama serve
    ```

**Step 2: Start the ComfyUI Server**

*   In your WSL Ubuntu terminal, run:
    ```bash
    source /home/cfrost/local-ai-project/ComfyUI/venv/bin/activate
    python3 /home/cfrost/local-ai-project/ComfyUI/main.py --listen
    ```

**Step 3: Start the Open WebUI Container**

*   In a Windows CMD or PowerShell, run:
    ```bash
    docker start open-webui
    ```

**Step 4: Access Open WebUI**

*   Open your web browser and go to `http://localhost:3000`.

---

## Section 3: How to Stop Your Local AI Assistant

*   **Stop Open WebUI:** In a Windows CMD or PowerShell, run `docker stop open-webui`.
*   **Stop ComfyUI & Ollama:** In the terminals where they are running, press `Ctrl+C`.

---

## Section 4: Troubleshooting

*   **Problem:** Image generation is failing.
    *   **Solution:** Ensure ComfyUI is running with the `--listen` flag.

*   **Problem:** Generated images are random or do not match the prompt.
    *   **Solution:** Ensure the "Positive Prompt Input" in Open WebUI's image generation settings is correctly mapped to node `6`.

*   **Problem:** Image generation is stuck on a previous prompt.
    *   **Solution:** Stop and restart all components (Ollama, ComfyUI, and Open WebUI).

---

## Section 5: Feature Tests

*   **Image Generation:** Use the image generation toggle and a detailed prompt like: "A majestic, bioluminescent jellyfish floating through a surreal, underwater forest of glowing coral..."
*   **Document Analysis (RAG):** Upload a `.txt` file and ask questions about its content.
*   **Coding:** Use a model like `llama3:instruct` and ask it to write a function.
*   **Web Search:** Use the `#` command followed by a URL to summarize a web page or YouTube video.
