This project is built using pure PHP with no frameworks and no external dependencies to keep the system lightweight, portable, and easy to deploy in any environment. 
The architecture follows SOLID principles and a clean layered structure:
Contracts Layer (LLMInterface) – Defines a common interface for any AI model integration.
External Layer (ClaudeAIClient) – Handles communication with the external LLM API only.
Factory Layer (LLMFactory) – Responsible for creating LLM objects dynamically (Factory Pattern).
Service Layer (LLMService) – Contains application logic (code processing, highlighting, explanation flow).
Bootstrap Layer – Central dependency wiring and configuration loading.
UI Layer (Index.php) – Web interface, user input handling, session history, and rendering.

Design Patterns Used 
Factory Pattern -> Dynamic LLM creation
Strategy Pattern -> Swappable AI providers via LLMInterface
Dependency Injection -> LLMService depends on abstraction, 

use Claude AI
