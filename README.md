# GPT-OSS Tool Call Evaluation

E2E test scripts for validating `tool_choice="required"` support on GPT-OSS Harmony models served by [vLLM](https://github.com/vllm-project/vllm).

Related PR: [vllm-project/vllm#33306](https://github.com/vllm-project/vllm/pull/33306)

## Scripts

### `e2e_gptoss_tool_choice.py`

14 scenario-based tests that verify `tool_choice="required"` produces valid tool calls across diverse inputs:

| # | Scenario | Description |
|---|----------|-------------|
| 1 | simple_weather | Basic single tool call |
| 2 | select_from_multiple | Choose correct tool from 3 options |
| 3 | calculation | Math expression with special characters |
| 4 | multi_turn | Tool call after prior conversation context |
| 5 | nested_json_args | Tool call with complex nested JSON |
| 6 | special_chars | User message contains `<` and `>` operators |
| 7 | long_prompt | Long user message that should still produce tool call |
| 8 | html_content | Create a file with HTML (contains `<` and `>`) |
| 9 | five_tools_available | All 5 tools available, model must pick at least one |
| 10 | multi_turn_with_tool_result | Follow-up after tool result (full tool loop) |
| 11 | korean_unicode | Non-English user message (Korean) |
| 12 | with_system_message | System prompt + user request |
| 13 | no_arg_tool | Tool with no required parameters |
| 14 | chain_reasoning | Request implies tool chaining |

**Usage:**
```bash
# Start vLLM server:
vllm serve openai/gpt-oss-120b --tool-call-parser openai --enable-auto-tool-choice

# Run all 14 scenarios:
python e2e_gptoss_tool_choice.py --model openai/gpt-oss-120b -v

# Run specific scenario:
python e2e_gptoss_tool_choice.py --model openai/gpt-oss-120b --scenario simple_weather
```

### `run_tool_call_cases.py`

11 test cases covering tool call functionality end-to-end, including a **batch test** that sends N requests with `tool_choice="required"` and reports success rate.

**Usage:**
```bash
# Run all single-request smoke tests (default, excludes batch):
python run_tool_call_cases.py --model openai/gpt-oss-120b

# Run 100-request batch test for tool_choice=required:
python run_tool_call_cases.py --model openai/gpt-oss-120b --case tool_choice_required_batch --n 100

# Run everything including batch:
python run_tool_call_cases.py --model openai/gpt-oss-120b --case tool_choice_required_batch
```

## Results (gpt-oss-120b)

- **14 E2E scenarios**: 14/14 passed (100%)
- **100-request batch** (`tool_choice=required`): 100/100 tool calls produced (100%)
