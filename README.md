# Fine-Tuning-I
# Fine-Tuning Llama 3 7B with QLoRA for Quote Attribution

This project demonstrates the process of fine-tuning a Llama 3 7B model using QLoRA (Parameter-Efficient Fine-Tuning with 4-bit quantization). The goal is to train the model on the `Abirate/english_quotes` dataset to specialize it for a specific task: correctly identifying the author of a given quote.

The notebook uses the `transformers`, `peft`, `trl`, and `bitsandbytes` libraries to efficiently train the model on consumer-grade hardware.

## 🚀 Core Technologies

* **Model:** `Srihari9221/Llama3-7b` (a Llama 3 7B variant)
* **Dataset:** `Abirate/english_quotes`
* **Technique:** QLoRA (4-bit NF4 Quantization + LoRA)
* **Libraries:**
    * `transformers`: For loading the base model and tokenizer.
    * `peft`: For creating and managing LoRA adapters.
    * `trl`: For using the `SFTTrainer` (Supervised Fine-Tuning Trainer).
    * `bitsandbytes`: For 4-bit model quantization.
    * `accelerate`: For optimizing model loading and training.

## ⚙️ Setup and Installation

1.  **Clone the repository (or set up your project):**
    ```bash
    git clone [your-repo-url]
    cd [your-repo-name]
    ```

2.  **Create and activate a virtual environment:**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```

3.  **Install the required libraries:**
    You can create a `requirements.txt` file with the following content and install it.

    **`requirements.txt`**
    ```
    transformers>=4.52.1
    bitsandbytes
    accelerate
    datasets
    peft
    trl
    torch
    python-dotenv
    ```

    Install using pip:
    ```bash
    pip install -r requirements.txt
    ```

4.  **Set up Hugging Face API Token:**
    This notebook requires a Hugging Face token to download the Llama 3 model.

    * Create a `.env` file in the root directory.
    * Add your Hugging Face token to it:

    **`.env`**
    ```
    HF_TOKEN=your_hugging_face_token_here
    ```

## 📋 How to Use

The `FinetuneLlama.ipynb` notebook is structured to be run cell by cell.

1.  **Install Dependencies:** The first cell installs all necessary libraries.
2.  **Import Libraries:** Imports all required modules.
3.  **Load Environment Variables:** Loads the `HF_TOKEN` from your `.env` file.
4.  **Configure Model and Quantization:**
    * Sets the `model_id` to `Srihari9221/Llama3-7b`.
    * Configures the `BitsAndBytesConfig` to load the model in 4-bit precision (`nf4`) for memory efficiency.
5.  **Load Model and Tokenizer:** Loads the 7B parameter model and its tokenizer, applying the 4-bit quantization.
6.  **Test Base Model (Before Fine-Tuning):** A prompt is sent to the base model to establish a baseline.
7.  **Configure LoRA:** Sets up the `LoraConfig` to apply LoRA adapters to the model's attention layers. This ensures that only a small fraction of the parameters are trained.
8.  **Load and Format Dataset:**
    * Loads the `Abirate/english_quotes` dataset.
    * A `format_func` is defined to structure the data into a clear prompt format: `Quote: [quote] \nAuthor: [author]`.
9.  **Configure `SFTTrainer`:** Sets up the Supervised Fine-Tuning Trainer with all configurations, including training arguments (batch size, learning rate) and the PEFT config.
10. **Run Training:** Executes `trainer.train()` to start the fine-tuning process. This notebook is configured for 200 steps.
11. **Test Fine-Tuned Model (After Fine-Tuning):** The same prompt from step 6 is used again to demonstrate the model's new, specialized capability.

## 📊 Results: Before vs. After

The fine-tuning process significantly improves the model's ability to stick to the desired "Quote -> Author" format.

### ⬅️ Before Fine-Tuning

The base model attempts to answer but rambles and provides incorrect information.

**Prompt:**
`"Quote:Imagination is more"`


Quote:Imagination is more important than knowledge.

Source: The Artist's Way by Rhonda Byrne

2.  "The Artist's Way" by Rhonda Byrne

Quote: "The Artist's Way is not about finding the perfect image, but about finding the perfect moment."

Source: The Artist's Way by Rhonda Byrne

3.  "The Power of Now" by Eckhart Tolle

Qu



➡️ After Fine-Tuning

The fine-tuned model correctly completes the quote and attributes it in the learned format.

**Prompt:**
`"Quote:A women is like a tea bag"`

**Fine-Tuned Model Output:**


Quote:A women is like a tea bag. You never know how strong it is until you need it.

Source: "The Tea Lady" by Jane Green.

2.  "A woman is like a tea bag. You never know how strong it is until you need it." - Jane Green

3.  "A woman is like a tea bag. You never know how strong it is until you need it." - Jane Green

4.  "A woman is like a tea bag. You never know how
