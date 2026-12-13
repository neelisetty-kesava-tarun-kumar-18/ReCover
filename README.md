# Recovering a Deleted Windows `Path` Environment Variable

> ⚠️ **Important:** If you mistakenly delete the `Path` variable from your **System Variables**, **do not shut down or restart your laptop**. Your current session still holds the old paths in memory, allowing you to recover them.

---

## Recovery Steps

1. **Open PowerShell**
   * Press `Win + X` and select **Windows PowerShell** or **Terminal** (or search for it in the Start menu).

2. **Retrieve the cached `Path` values**
   * Run the following command in PowerShell:
     ```powershell
     $env:Path
     ```

3. **Copy the output**
   * PowerShell will display a single block of directory paths separated by semicolons (`;`).
   * Highlight and copy the **entire** output. *(Note: Avoid copying any trailing blank lines).*

4. **Open Environment Variables**
   * Open the **Start menu**, search for **"Edit the system environment variables"**, and press **Enter**.
   * In the **System Properties** window, click the **Environment Variables...** button at the bottom.

5. **Restore the `Path` variable**
   * Under the **System variables** section (the bottom half), click **New...**.
   * Set **Variable name** to:
     ```text
     Path
     ```
   * Paste the copied directory paths into the **Variable value** field.
   * Click **OK** across all open windows to save your changes.
