# Getting started: run the app on your own computer

These steps take a fresh computer to the app running in your browser. They use
the team's frozen corpus, so nothing has to be downloaded from EDGAR.

**You need:** Python 3.10 or newer, Git, and an NUS School of Computing account
for a SOCLAAS API key. See [`GIT_WORKFLOW.md`](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/blob/main/GIT_WORKFLOW.md) for Git setup and the branching
workflow.

1. **Clone the repository.**

   ```bash
   git clone https://github.com/niclow236/bt4103-team8-sec-filing-assistant.git
   cd bt4103-team8-sec-filing-assistant
   ```

2. **Create and activate a virtual environment.**

   macOS or Linux:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

   Windows (PowerShell):

   ```powershell
   py -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

3. **Install the dependencies.**

   ```bash
   pip install -r requirements.txt
   ```

4. **Add your settings.** Copy the template:

   ```bash
   cp .env.example .env      # Windows: copy .env.example .env
   ```

   Then open `.env` and:

   - set `EDGAR_IDENTITY` to your own name and email, for example
     `EDGAR_IDENTITY=Jane Tan jane@example.com`. The SEC requires it on every
     request to EDGAR.
   - remove the `#` from `# SOCLAAS_API_KEY=` and paste your key after the `=`.
     [Setting up SOCLAAS](https://github.com/niclow236/bt4103-team8-sec-filing-assistant#setting-up-soclaas) shows how to make a key.
   - optionally, do the same for `# MISTRAL_API_KEY=`, the fallback when
     SOCLAAS is down. [Setting up Mistral](https://github.com/niclow236/bt4103-team8-sec-filing-assistant#setting-up-mistral) shows how.
     Mistral now charges for API usage, so this key needs billing set up on
     your Mistral account, and each answer from it costs money.

   `.env` is git-ignored, so your keys stay on your computer.

5. **Download the data and build the search indexes.**

   ```bash
   python -m src.demo prepare
   ```

   This downloads the frozen corpus (about 9 MB), checks its hash, builds the
   keyword index, downloads the embedding model and builds the dense index.
   The dense index is the slow part: it takes several hours on a laptop CPU the
   first time. If it stops, run the command again and it picks up where it
   left off.

6. **Check that everything is in place.**

   ```bash
   python -m src.demo check
   ```

   Every line should pass. A missing Mistral key is only a warning.

7. **Start the app.**

   ```bash
   python -m src.demo start
   ```

   The app opens in your browser at <http://localhost:8501>. The first
   question takes about 25 seconds while the embedding model loads; the ones
   after it are much faster.

[Running the demo](https://github.com/niclow236/bt4103-team8-sec-filing-assistant#running-the-demo) in the README explains what `prepare`,
`check` and `start` do in detail. Running the test suite and building your own
corpus from EDGAR are also covered in the [README](https://github.com/niclow236/bt4103-team8-sec-filing-assistant#readme).
