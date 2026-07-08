# ⚡ Bot12 MCP Server - Quick Start (30 Minutes)

## What You're Getting

✅ **bot12_mcp_template.py** - Complete MCP server template with 9 pre-built tools  
✅ **BOT12_MCP_SETUP_GUIDE.md** - Detailed 7-step customization guide  
✅ **requirements.txt** - All dependencies  
✅ **.env.example** - Configuration template  

## 5-Minute Summary

**What is MCP?** Model Context Protocol lets AI assistants (like Claude) call functions from your applications.

**What's in the template?** 9 pre-built tools:
1. `get_account_balance()` - Get your balance
2. `get_active_positions()` - See open trades
3. `get_market_price(symbol)` - Get current prices
4. `execute_trade(...)` - Place a trade
5. `close_position(id)` - Close a trade
6. `get_trade_history()` - See past trades
7. `generate_performance_report()` - Get stats
8. `get_system_status()` - Bot health check
9. `get_bot_logs()` - See recent logs

## 30-Minute Quick Start

### Step 1: Install (5 min)
```bash
pip install -r requirements.txt
```

### Step 2: Customize (15 min)
Open `bot12_mcp_template.py` and find these 4 functions:

```python
1. get_account_from_bot()        # Line ~90
2. get_positions_from_bot()       # Line ~105
3. get_market_data_from_bot()     # Line ~125
4. [Tool implementations]         # Throughout the file
```

Replace the placeholder code (marked with TODO) with your actual bot12 functions.

### Step 3: Test (10 min)

**Option A: Quick Python Test**
```bash
python bot12_mcp_template.py
# Should start without errors
```

**Option B: MCP Inspector (Recommended)**
```bash
npx @modelcontextprotocol/inspector python bot12_mcp_template.py
# Opens web UI where you can test each tool
```

## Common Issues & Fixes

**ImportError: No module named mcp**
```bash
pip install -r requirements.txt
```

**Tool not showing in Claude**
- Restart Claude Desktop
- Check claude_desktop_config.json syntax
- Use absolute path to bot12_mcp_template.py

**TypeError: expected AccountInfo, got dict**
- Make sure you return the Pydantic model, not dict
- Use `AccountInfo(...)` not `{...}`

## Success Checklist

- [ ] Installed requirements
- [ ] Customized 4 helper functions
- [ ] Ran template: `python bot12_mcp_template.py`
- [ ] Tested with MCP Inspector
- [ ] All tools show in web UI
- [ ] Added to Claude Desktop config

## Next Steps

Read **BOT12_MCP_SETUP_GUIDE.md** for complete 7-step setup with:
- Detailed customization walkthrough
- Claude Desktop integration
- Security hardening
- Deployment options
- Troubleshooting

**You're ready! Go customize bot12_mcp_template.py now!** 🚀
