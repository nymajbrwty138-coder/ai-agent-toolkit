# Minimal Agent Loop (Conceptual)

```python
def run_agent(user_goal: str, tools: dict, llm):
    history = [{"role": "user", "content": user_goal}]
    
    for step in range(12):  # safety limit
        response = llm.chat(history, tools=tools.keys())
        
        if response.is_final_answer:
            return response.content
            
        tool_name = response.tool_call.name
        args = response.tool_call.args
        
        try:
            result = tools[tool_name](**args)
        except Exception as e:
            result = f"Error: {str(e)}"
            
        history.append({"role": "assistant", "content": response.content})
        history.append({"role": "tool", "name": tool_name, "content": str(result)})
    
    return "Reached maximum steps."
```
