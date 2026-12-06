# Add groceries to ICA from ChatGPT

This guide connects ChatGPT to one ICA shopping list through Home Assistant’s built-in Model Context Protocol (MCP) server. You’ll create a script, test it in Home Assistant, then connect it to ChatGPT and verify that a new item reaches the ICA app.

Codex (ChatGPT) wrote this guide. The contributor uses the ChatGPT → Home Assistant → ICA workflow on their own Home Assistant installation. We tested this example on that installation with ChatGPT and OAuth. The new item appeared unchecked in ICA’s web shopping list, and the contributor also confirmed it in the ICA mobile app.

Start with `ha-ica-todo` v0.10.0 and at least one ICA list selected in the integration’s settings. The Home Assistant menu paths below follow 2026.12. You’ll also need a ChatGPT account or workspace that allows custom MCP plugins with write actions. [ICA integration setup](https://github.com/LazyTarget/ha-ica-todo#configuration) · [ChatGPT availability and permissions](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)

## 1. Find your ICA list in Home Assistant

Open **Developer tools → States** and find the `todo` entity for your ICA list. For a list named **Handla**, the entity ID might be `todo.ica_handla`. Copy the actual ID shown in your installation.

## 2. Configure and reload the script

Add this block at the top level of `scripts.yaml`, alongside any existing scripts. Replace `todo.ica_handla` with the entity ID you copied. The script always uses that list. Once you’ve saved the file, run `script.reload` from **Developer tools → Actions**. [Home Assistant script configuration](https://www.home-assistant.io/integrations/script/#configuration)

```yaml
ica_add_groceries:
  alias: Add groceries to ICA
  description: Add product names to the configured ICA list and report which are pending.
  mode: queued
  variables:
    list_entity: todo.ica_handla
  fields:
    items:
      description: Product names, one per entry.
      required: true
      selector:
        text:
          multiple: true
  sequence:
    - variables:
        requested: >-
          {{ items | default([]) | map('trim') | map('lower')
             | reject('eq', '') | unique | list }}
    - action: ica.upsert_shopping_list
      target:
        entity_id: "{{ list_entity }}"
      data:
        rows: "{{ requested }}"
        conflict_mode: IGNORE
      response_variable: reply
    - variables:
        ica_list: "{{ (reply.get(list_entity) or {}).get('data') or {} }}"
        pending_names: >-
          {{ ica_list.get('rows', [])
             | rejectattr('isStrikedOver', 'sameas', true)
             | map(attribute='productName', default='')
             | map('trim') | map('lower') | list }}
        result:
          list: "{{ ica_list.get('title', list_entity) }}"
          on_list: "{{ requested | select('in', pending_names) | list }}"
          not_confirmed: "{{ requested | reject('in', pending_names) | list }}"
    - stop: ICA request finished
      response_variable: result
```

## 3. Test the script in Home Assistant

Open **Developer tools → Actions**, switch to YAML mode, and run the example below. Use items you want to add, since the action writes to the configured ICA list.

```yaml
action: script.ica_add_groceries
data:
  items: [mjölk, ägg]
```

If `mjölk` appears as unchecked and `ägg` only has a checked-off row, the response might look like this.

```json
{
  "list": "Handla",
  "on_list": ["mjölk"],
  "not_confirmed": ["ägg"]
}
```

`on_list` means the item appears as unchecked in ICA’s response. It includes both newly added items and items that were already unchecked. With `IGNORE`, a matching checked-off row can prevent a new row from being added. In that case the item appears under `not_confirmed`. Check that the response names the expected list and that the unchecked items appear in the ICA app. [ICA conflict modes](https://github.com/LazyTarget/ha-ica-todo#services)

The contributor’s everyday setup enforces a shared limit of 30 new items per rolling 10 minutes across all calls and lists handled by its ICA tool. This limit is enforced in Home Assistant. The example here queues calls to the script. It has no rolling item limit.

## 4. Connect ChatGPT and test the whole chain

### Prepare Home Assistant

1. Open **Settings → Automations & scenes → Scripts** and select **Add groceries to ICA**. From the script’s menu, open **Settings → Voice assistants**, then enable **Assist** under **Expose**. [Exposing a script to Assist](https://www.home-assistant.io/voice_control/exposing_scripts_to_llms/#exposing-a-script-to-assist)
2. Open **Settings → System → AI**. Enable **Model Context Protocol** if prompted. Under **Individual URLs**, copy the **Device control** URL. Its path is `/api/mcp/assist`. This URL also offers tools for other entities and scripts you’ve exposed to Assist. Review those exposures before connecting. [Home Assistant MCP settings](https://www.home-assistant.io/integrations/mcp_server/#configuration-options)
3. **For this direct connection, the MCP URL must be publicly reachable over HTTPS.** ChatGPT calls it from the cloud. Use your existing external Home Assistant HTTPS address or enable **Remote access** under **Settings → Home Assistant Link**. Combine the external address with the copied MCP path if Home Assistant shows a local address. The result should look like `https://ha.example.com/api/mcp/assist`. Check from mobile data that the external address opens the Home Assistant sign-in page. Keep OAuth enabled for the MCP connection. [Home Assistant remote access](https://www.home-assistant.io/docs/configuration/remote/) · [Home Assistant Link setup](https://support.nabucasa.com/hc/en-us/articles/40241458926365-Connect-an-AI-agent-to-Home-Assistant-with-Home-Assistant-Link)

### Create the plugin in ChatGPT

1. In ChatGPT on the web, open **Plugins**. Select the **+** button, then **Add custom MCP server**. Name it **ICA**. [Open ChatGPT Plugins](https://chatgpt.com/plugins)
2. To add an icon, select **Choose icon** in the creation form and upload a square PNG. A 256 × 256 PNG under 10 KB worked in the tested form. You can use a shopping-basket image or your own ICA icon. If the icon picker is unavailable, you can continue with the default icon.
3. Under **Connection**, paste the full public HTTPS MCP URL. Set authentication to **OAuth**. Review the warning, check **I understand and want to continue**, and select **Create as a plugin**. [OpenAI’s custom MCP setup](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)
4. Choose **Connect** or **Continue to Home Assistant** when prompted. Sign in with a Home Assistant account that can run the script and authorize the connection. Install the plugin if ChatGPT offers an **Install** button. [Home Assistant’s ChatGPT setup](https://www.home-assistant.io/integrations/mcp_server/#example-chatgpt) · [OpenAI’s plugin test steps](https://developers.openai.com/plugins/deploy/connect-chatgpt#check-tool-selection)

### Send a test request from ChatGPT

Start a new chat, type `@`, and select **ICA**. The uploaded icon appears beside the plugin name in the picker. Ask for an item you want that isn’t already on the list, for example “Lägg till kaffe på ICA-listan.” Approve the action if ChatGPT asks. Open the ICA app and verify that the item appears unchecked on the list you configured in step 2.

If ChatGPT connects but can’t find the script, check that **Assist** exposure is enabled and that the connection uses `/api/mcp/assist`. Refresh the plugin’s tool list in ChatGPT if you changed the script or exposed it after connecting. [Refreshing MCP tools](https://developers.openai.com/plugins/deploy/connect-chatgpt#refresh-metadata)
