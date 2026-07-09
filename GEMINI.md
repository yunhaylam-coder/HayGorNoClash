# Workspace Instructions (GEMINI.md)

## Foundational Mandates

- **Template Management**: 
    - `HayGorNoClash.ini` is the **only** active template that should be modified for rule updates, strategy group changes, or reordering.
    - `ACL4SSR_Online_Full_NoAuto.ini` is a **Reference Only** file. It must remain in its original state to serve as a baseline.
- **Naming Conventions & Formats**: 
    - Strategy groups (`custom_proxy_group`) should follow the emoji-prefix convention (e.g., `🌏 Google`, `🍎 苹果服务`, `📲 电报消息`).
    - Use clear and consistent labels for new rulesets.
    - **Ruleset Format**: Do **not** use YAML (`.yaml`) rulesets or rule providers. Always use subconverter-compatible `.list` format (such as plain-text domain/IP list files from `blackmatrix7/ios_rule_script` or `ACL4SSR`).
- **Rule Ordering & Consolidation**: 
    - Maintain the hierarchical order: 
        1. Ad/Program Blocking
        2. Basic Direct (LAN/UnBan)
        3. Specific Proxied Services (Google, Telegram, AI)
        4. Media Services (YouTube, Netflix, Apple TV, etc.)
        5. Ecosystem Services (Microsoft, Apple)
        6. Games & Downloads
        7. General Proxy (GFW List)
        8. Domestic Direct (China Domains/IPs)
        9. Final Match (漏网之鱼)
    - **Consolidation**: Group ruleset sources targeting the same ecosystem or service (e.g. OpenAI, Claude, Gemini, Twitter under `💬 Ai平台`) consecutively and map them to the same strategy group.
- **Tool Usage**: 
    - When updating `.ini` files, ensure the `custom_proxy_group` format is strictly followed. Use backticks as delimiters:
        - **Static/Manual Selection**: `` `Group`select`[]SubGroup1`[]SubGroup2` `` (e.g., `` `🚀 节点选择`select`[]🇭🇰 香港节点`[]🇨🇳 台湾节点` ``).
        - **Regex-based Filtering**: `` `Group`select`regex_pattern` `` (e.g., `` `🇭🇰 香港节点`select`(港|HK|hk)` ``).
