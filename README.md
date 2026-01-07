# AgentSDK-Swift

A Swift implementation of the OpenAI Agents SDK, allowing you to build AI agent applications with tools, guardrails, and multi-agent workflows.

## Status

🚧 **Early Development** - This project is a Swift port of the [OpenAI Agents Python SDK](https://github.com/openai/openai-agents-py) and is currently in early development.

## Features

- 🤖 Create AI agents with custom instructions and tools
- 🛠️ Define and use tools as Swift functions
- 🔄 Hand off between multiple agents for complex workflows
- 🛡️ Apply guardrails to ensure safe and high-quality outputs
- 📊 Stream responses in real-time
- 📝 Support for OpenAI's latest models 

## Requirements

- Swift 6.0+
- macOS 13.0+ / iOS 16.0+
- OpenAI API Key

## Installation

### Swift Package Manager

Add the following to your `Package.swift` file:

```swift
dependencies: [
    .package(url: "https://github.com/fumito-ito/AgentSDK-Swift.git", from: "0.1.0")
]
```

## Quick Start

Here's a simple example to get you started:

```swift
import AgentSDK_Swift

// Register OpenAI models
ModelProvider.shared.registerOpenAIModels(apiKey: "your-api-key-here")

// Create a tool that calculates a sum
let calculateTool = Tool<Void>(
    name: "calculateSum",
    description: "Calculate the sum of two numbers",
    parameters: [
        Tool.Parameter(
            name: "a",
            description: "First number",
            type: .number
        ),
        Tool.Parameter(
            name: "b",
            description: "Second number",
            type: .number
        )
    ],
    execute: { parameters, _ in
        guard let a = parameters["a"] as? Double,
              let b = parameters["b"] as? Double else {
            return "Invalid numbers provided"
        }

        let sum = a + b
        return "The sum of \(a) and \(b) is \(sum)"
    }
)

// Create agent with the calculation tool
let agent = Agent<Void>(
    name: "CalculatorAssistant",
    instructions: """
    You are a helpful assistant that can perform math calculations.
    When asked about calculations, use the calculateSum tool to add numbers together.
    """
).addTool(calculateTool)

// Run the agent
Task {
    do {
        let result = try await AgentRunner.run(
            agent: agent,
            input: "What is 42 + 17?",
            context: ()
        )
        
        print(result.finalOutput ?? "No output")
    } catch {
        print("Error: \(error)")
    }
}
```

## Advanced Usage

### Using Guardrails

```swift
// Create a length guardrail
let lengthGuardrail = InputLengthGuardrail(maxLength: 500)

// Create an agent with the guardrail
let agent = Agent<Void>(
    name: "AssistantWithGuardrails",
    instructions: "You are a helpful assistant.",
    guardrails: [lengthGuardrail]
)
```

### Multi-Agent Handoffs

```swift
// Create specialized agents
let weatherAgent = Agent<Void>(name: "WeatherAgent", instructions: "...")
    .addTool(weatherTool)

let travelAgent = Agent<Void>(name: "TravelAgent", instructions: "...")
    .addTool(travelTool)

// Create main agent with handoff to weather agent
let mainAgent = Agent<Void>(
    name: "MainAgent",
    instructions: "You are a helpful assistant.",
    handoffs: [
        Handoff.withKeywords(
            agent: weatherAgent,
            keywords: ["weather", "temperature", "forecast"]
        ),
        Handoff.withKeywords(
            agent: travelAgent,
            keywords: ["travel", "flight", "hotel", "booking"]
        )
    ]
)
```

### Streaming Responses

```swift
// Run with streaming
let result = try await AgentRunner.runStreamed(
    agent: agent,
    input: "Tell me about the weather in London",
    context: ()
) { content in
    // Process each chunk as it arrives
    print(content, terminator: "")
}
```

## Running the Example

The project includes a simple example application that demonstrates how to use the SDK.

To run the example:

1.  **Set your OpenAI API Key**:

    Provide your OpenAI API key as an environment variable.

    ```bash
    export OPENAI_API_KEY="your_api_key_here"
    ```

2.  **Run the `SimpleApp` target**:

    Use the following command to run the example application.

    ```bash
    swift run SimpleApp
    ```

3.  **Expected Output**:

    You should see output similar to the following, where the agent uses the `calculateSum` tool to answer the question.

    ```
    🤖 AgentSDK-Swift Simple Demo
    ==============================

    Sending query: What is 42 + 17?
    The sum of 42 and 17 is 59.

    Demo complete! 👋
    ```

## Documentation

Documentation is currently in development. For now, please refer to the source code and examples for usage guidance.

## Contributing

Contributions are welcome! Feel free to open issues or submit pull requests.

## License

This project is licensed under the MIT License - see the LICENSE file for details.
