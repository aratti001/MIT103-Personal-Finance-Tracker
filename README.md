# Personal Finance Tracker – Phase 2

MIT103 Assessment 3. A console-based classroom application built on the Phase 1 tracker. All example data is fictional.

## Run in Google Colab
1. Open the final `.ipynb` file in Google Colab.
2. Upload `MIT103_A3_Revised_T3_2026_Sample_Transactions.csv` using the Files panel. Keep it unchanged.
3. To resume a session, also upload your previously downloaded `my_transactions.csv` before running the notebook.
4. Run the definition cells in order, then `main()`. Set two fictional demo passwords privately (8+ characters); sign in with `admin` or `viewer`. No credentials are written to disk. Set passwords again after restart.
5. Admin can add, display, search, delete and display category totals; Viewer can display and search. Hidden write choices still check permissions inside the functions. Option 7 switches accounts; option 5 exits.
6. Changes are saved automatically to `my_transactions.csv`; download this file before resetting Colab. Re-upload it in a new runtime to restore changes.

## Data and safety
CSV fields: `transaction_id,date,category,description,amount`. IDs are unique; dates DD/MM/YYYY; positive amounts are income, negative are expenses. A malformed CSV is rejected with a clear message to avoid overwriting records with a partial list. Only synthetic data belongs in this repository. No actual credentials, verifier dumps, or real financial data. The original sample is never overwritten.

The app demonstrates PBKDF2-HMAC-SHA256 with random salts and constant-time digest comparison. It is not production security: a notebook user can modify its code and access local CSVs directly. Production use requires independent authentication/authorisation, restricted storage and encryption, among other controls.

## Development
Phase 1 class/functions → unique IDs and core operations → CSV persistence → authentication, permissions and category totals. Review the actual commit history for the stages.

## Assistance
ChatGPT assisted with the implementation draft, explanation, testing guidance, report drafting and Git workflow. Review and adapt the work and follow institutional requirements for permitted assistance.
