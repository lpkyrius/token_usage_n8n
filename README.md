# Token Usage Tracker for n8n Workflows

Hi everyone,

After combining information from multiple sources and some trial and error, I created this workflow to help you track AI token usage more easily within n8n.

## What it does

- **Reusable Workflow** – Call this workflow from any other workflow by passing required parameters, especially the `execution_id`, which is essential.
- **Get Execution** – Retrieves the full JSON content of the specified workflow execution.
- **Custom Price Table** – Retrieves pricing data for OpenAI, DeepSeek, and other models from a manually maintained table. Keep this updated for accurate cost calculation.
- **Map JSON** – Extracts detailed token usage metrics and identifies models used (note: occasionally `model_name` may appear as `"unknown"`).
- **Return Totals** – Summarizes token usage and costs in an organized way.

## Important Usage Notes

- 🆕 Always use the latest version of the **Execute Workflow** node.  
- ⚠️ This workflow **must be run at the very end** of the main workflow that calls it.  
- ⚙️ Make sure to **disable** the **“Wait until finished”** setting on the Execute Workflow node.  
- 🆔 The workflow requires several input parameters such as `execution_id`, `user_id`, `message_id`, etc., used in SQL nodes.  
- 📊 It extracts detailed token usage metrics plus the models involved.  
- Any changes in the **Start** node parameters require you to create new Execute Workflow nodes to recognize them—behavior source currently unknown.

## How to get started

1. Import this workflow JSON into your n8n instance.  
2. Call it from your main workflow by passing the necessary parameters, particularly the `execution_id` of the target execution.  
3. Ensure your price table for API models is kept up to date for correct cost computations.  
4. Use the summarized totals output for monitoring, reporting, or billing purposes.

---

Feel free to open issues or suggest enhancements. This workflow aims to simplify tracking and managing your AI token usage efficiently within your n8n automation pipelines.
