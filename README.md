# Drone Medicine Delivery using Agentic AI and n8n

An intelligent drone medicine delivery automation system built using **n8n, AI Agents, LLMs, Webhooks, Memory, and Human-in-the-Loop Approval**.

This project simulates a real-world scenario where a village requests medicine delivery through a drone delivery company. Before dispatching a drone, the system validates the delivery location, evaluates available drones, checks delivery conditions, and verifies the safety of the proposed delivery plan.

The workflow uses multiple AI agents to plan, evaluate, and improve delivery decisions. A separate Critic Agent reviews the planner's decision to ensure that the proposed delivery is safe. If the plan fails the safety review, it is sent back to the planning agent for correction.

The system also maintains memory of previous deliveries to villages and requires human approval for high-risk deliveries before drone takeoff.

## Key Features

- **Webhook Integration:** Receives medicine delivery requests and initiates the workflow.
- **Location Guardrails:** Validates whether the requested delivery location is permitted.
- **ReAct Planning Agent:** Evaluates distance, weather conditions, and drone availability to select a suitable drone.
- **Critic / Reflection Agent:** Independently reviews the delivery plan for safety.
- **Self-Correction Loop:** Sends unsafe plans back to the planner for improvement and re-evaluation.
- **Memory Integration:** Maintains information about previous deliveries to support future decisions.
- **Human-in-the-Loop Approval:** Requests human manager approval for high-risk deliveries before takeoff.
- **Automated Workflow:** Connects all decision-making stages through n8n.

## Technologies Used

- n8n
- Agentic AI
- Large Language Models (LLM)
- ReAct Agent
- Reflection / Critic Agent
- Webhooks
- AI Memory
- Human-in-the-Loop (HITL)
- Workflow Automation

## Workflow Architecture

1. **Request Initiation:** A medicine delivery request is received through a webhook.
2. **Location Validation:** Guardrails verify whether the destination is an authorized delivery location.
3. **Delivery Planning:** The ReAct Agent evaluates delivery conditions and selects the most suitable drone.
4. **Safety Evaluation:** The Critic Agent independently reviews the proposed delivery plan.
5. **Plan Correction:** Unsafe plans are returned to the planning agent for modification.
6. **Memory and Approval:** Previous delivery information is considered, and high-risk deliveries require human approval.
7. **Drone Dispatch Decision:** The validated and approved plan proceeds towards drone takeoff.

## Project Objective

To develop an intelligent, multi-agent delivery management system that combines autonomous planning, independent safety evaluation, memory, and human supervision to make drone-based medicine delivery more reliable and controlled.

**Project Category:** Agentic AI | Multi-Agent Systems | Intelligent Automation | Drone Delivery
