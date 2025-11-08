# Agent Component Library

## Overview

This repository contains the **Component Catalog** for the Agent Builder Wizard. It serves as the single source of truth for all reusable agent building blocks that can be assembled into complete Agent Custom Resource Definitions (CRDs).

The catalog enables a **chat-based configuration experience** where developers select pre-built components instead of manually writing 345+ line YAML files.

---

## Repository Structure

```
agent-component-library/
├── mcpServers/          # MCP (Model Context Protocol) server connections
├── tools/               # Agent tools with server dependencies
├── knowledgeBases/      # RAG knowledge base configurations
├── llm-profiles/        # LLM model and parameter presets
├── personas/            # Agent personality and tone profiles
└── README.md           # This file
```

---

## Component Types

### 1. MCP Servers (`/mcpServers`)

Backend system connections that agents use to interact with external services.

**Files:**
- `ehr-server.yaml` - Electronic Health Record integration (OAuth2.1)
- `scheduling-system.yaml` - Appointment scheduling system (API Key)

**Metadata Fields:**
- `displayName`: Human-readable name shown in UI
- `description`: Detailed explanation of the server's purpose
- `category`: Grouping for UI organization
- `tags`: Searchable keywords

**Template Structure:** Complete MCP server configuration block

---

### 2. Tools (`/tools`)

Specific capabilities that agents can invoke, always connected to an MCP server.

**Files:**
- `patient-lookup.yaml` - Search patient records (depends on EHR server)
- `care-plan-manager.yaml` - Manage care plans (depends on EHR server)
- `appointment-scheduler.yaml` - Schedule appointments (depends on Scheduling server)

**Metadata Fields:**
- `displayName`: Name shown in tool selection UI
- `description`: What the tool does
- `dependsOnServer`: **URN of required MCP server** (critical for auto-inclusion)
- `category`: Tool grouping
- `tags`: Search keywords

**Template Structure:** Complete tool configuration with `mcp.serverRef`

**Key Feature:** The `dependsOnServer` field enables automatic dependency resolution. When a developer selects "Patient Lookup", the chatbot automatically includes the EHR server in the final CRD.

---

### 3. Knowledge Bases (`/knowledgeBases`)

RAG (Retrieval-Augmented Generation) knowledge sources for context-aware responses.

**Files:**
- `clinical-guidelines.yaml` - Evidence-based guidelines (Azure AI Search)
- `drug-interactions.yaml` - Medication database (Postgres pgvector)
- `provider-directory.yaml` - Healthcare provider directory (Azure AI Search)

**Metadata Fields:**
- `displayName`: Name shown in KB selection UI
- `description`: Content and use case
- `type`: Backend technology (AzureAISearch, PostgresPgvector)
- `category`: Knowledge domain
- `tags`: Search keywords

**Template Structure:** Complete knowledge base configuration with connection details

---

### 4. LLM Profiles (`/llm-profiles`)

Pre-configured LLM models with tuned parameters for specific use cases.

**Files:**
- `clinical-precise.yaml` - Low temperature (0.3) for factual accuracy
- `balanced-general.yaml` - Medium temperature (0.5) for versatile use
- `empathetic-creative.yaml` - Higher temperature (0.7) for patient communications

**Metadata Fields:**
- `displayName`: Profile name (e.g., "Clinical (Precise & Factual)")
- `description`: When to use this profile
- `useCase`: Example scenarios
- `tags`: Search keywords

**Template Structure:** Complete LLM configuration including provider, model, and parameters

**Purpose:** Developers choose a thinking style ("precise" vs "creative") instead of tuning temperature values manually.

---

### 5. Personas (`/personas`)

Agent personality profiles defining tone, domain expertise, and communication style.

**Files:**
- `clinical-specialist.yaml` - Professional, empathetic healthcare coordinator
- `data-analyst.yaml` - Analytical, objective data specialist
- `patient-advocate.yaml` - Warm, supportive patient-facing communicator

**Metadata Fields:**
- `displayName`: Persona name
- `description`: Personality and domain focus
- `domain`: Primary area of expertise
- `tags`: Search keywords

**Template Structure:** Complete persona configuration with `agentType`, `tone`, and `topics`

**Purpose:** Provides consistent personality and expertise definitions that influence AI-generated content (backstory, system prompts).

---

## File Format Convention

All component files follow this structure:

```yaml
# ---------------------------------
# METADATA FOR THE CHATBOT
# ---------------------------------
# displayName: Human Readable Name
# description: Detailed explanation...
# [additional metadata fields...]

# ---------------------------------
# THE ACTUAL YAML SNIPPET
# ---------------------------------
[componentType]Template:
  # This block gets injected into the final Agent CRD
  identity:
    urn: "urn:enterprise:..."
  # ... rest of configuration
```

**Key Points:**
- Metadata is in **YAML comments** at the top
- The template block name varies by type:
  - Tools: `toolTemplate:`
  - Knowledge Bases: `kbTemplate:`
  - LLM Profiles: `llmTemplate:`
  - Personas: `personaTemplate:`
  - MCP Servers: No wrapper (direct YAML)

---

## Usage in the Chatbot

### Initialization Phase
1. Clone/pull this repository
2. Scan each folder and parse all YAML files
3. Extract metadata from comments
4. Build in-memory catalogs:
   - `mcpServerMap{"urn": yaml_content}`
   - `toolList[{displayName, dependsOn, template}]`
   - `kbList[{displayName, template}]`
   - `llmProfileList[{displayName, template}]`
   - `personaList[{displayName, template}]`

### Selection Phase
- Present `displayName` values as dropdown/multi-select options
- Show `description` as tooltips
- Use `category` and `tags` for filtering/grouping

### Assembly Phase
1. User selects components
2. For tools: Resolve dependencies via `dependsOnServer` → auto-add MCP servers
3. Copy template blocks into final Agent CRD
4. Merge with user-provided text (name, goal, etc.)

---

## Adding New Components

### To Add a New Tool:

1. Create a new file: `tools/my-new-tool.yaml`
2. Add metadata comments at the top
3. Specify `dependsOnServer: urn:...` 
4. Define the `toolTemplate:` block
5. Commit to this repository
6. Chatbot will automatically discover it on next sync

**Example:**
```yaml
# displayName: Lab Results Analyzer
# description: Retrieves and analyzes patient lab results
# dependsOnServer: urn:enterprise:mcp:ehr-server:v1
# category: Clinical Analysis
# tags: [labs, diagnostics, results]

toolTemplate:
  identity:
    urn: "urn:enterprise:tool:lab-analyzer:v1"
  name: "labResultsAnalyzer"
  description: "Analyze patient lab results"
  mcp:
    serverRef:
      urn: "urn:enterprise:mcp:ehr-server:v1"
    toolName: "analyzeLabs"
  timeoutMs: 8000
```

---

## Component Dependencies

### Dependency Graph

```
Tools → MCP Servers (required, auto-resolved)
Knowledge Bases → None (standalone)
LLM Profiles → LLM Gateways (referenced by URN)
Personas → None (standalone)
```

**Critical Logic:**
- When a tool is selected, its `dependsOnServer` field is used to look up and automatically include the corresponding MCP server
- Multiple tools can share the same server (deduplication handled by chatbot)
- No circular dependencies exist

---

## Versioning Strategy

### Component Versioning
Each component has a URN with version suffix:
- `urn:enterprise:tool:patient-lookup:v1`
- Breaking changes → Increment version (`v2`)
- Keep old versions for backward compatibility

### Catalog Versioning
- This repository is version controlled via Git
- Use Git tags for catalog releases: `v1.0.0`, `v1.1.0`, etc.
- Chatbots can pin to specific catalog versions

---

## Best Practices

### 1. Descriptive Naming
- Use clear, domain-specific `displayName` values
- Write descriptions from the developer's perspective ("What will this do for me?")

### 2. Consistent URN Format
- `urn:[organization]:[type]:[name]:[version]`
- Example: `urn:enterprise:tool:appointment:v1`

### 3. Metadata Completeness
- Always include `displayName`, `description`, `tags`
- Use categories for logical grouping in UI

### 4. Security Considerations
- Never hardcode secrets in templates
- Always use `secretRef` for credentials
- Document required secrets in descriptions

### 5. Testing New Components
- Validate YAML syntax before committing
- Test component in an actual agent deployment
- Ensure dependencies are correctly specified

---

## Maintenance

### Regular Tasks
- **Weekly**: Review new component requests from developers
- **Monthly**: Audit unused components (consider deprecation)
- **Quarterly**: Update descriptions and metadata for clarity

### Deprecation Process
1. Add `# DEPRECATED:` comment to file
2. Update description to point to replacement
3. Keep file for 2 release cycles
4. Delete file and announce in changelog

---

## Examples

### Example 1: Developer Selects Two Tools from Same Server
**Selection:**
- ✅ Patient Lookup
- ✅ Care Plan Manager

**Chatbot Logic:**
1. Both tools depend on `urn:enterprise:mcp:ehr-server:v1`
2. Add EHR server to `spec.mcpServers` (once)
3. Add both tools to `spec.tools`

**Result:** Agent CRD has 1 server, 2 tools. No duplication.

---

### Example 2: Developer Builds Patient-Facing Agent
**Selections:**
- Persona: Patient Advocate
- LLM Profile: Empathetic (Creative & Conversational)
- Knowledge Base: Provider Directory
- Tool: Appointment Scheduler (auto-adds Scheduling server)

**Chatbot Action:**
- Uses "Patient Advocate" persona to generate warm, accessible system prompt
- Sets temperature to 0.7 for natural communication
- Includes provider directory for referral questions
- Enables appointment scheduling capability

---

## Integration with UI

The Agent Builder Wizard UI will:
1. Fetch this catalog on startup (clone from Git or API)
2. Parse metadata to build interactive selection menus
3. Display components grouped by category
4. Show dependency relationships visually
5. Preview final YAML before deployment

---

## Contributing

### Contribution Workflow
1. Fork this repository
2. Create a feature branch: `git checkout -b add-billing-tool`
3. Add your component file(s)
4. Test YAML validity
5. Submit pull request with description of new component
6. Platform team reviews and merges

### Component Review Checklist
- [ ] YAML syntax is valid
- [ ] Metadata includes all required fields
- [ ] Dependencies are correctly specified (for tools)
- [ ] URN follows naming convention
- [ ] Description is clear and actionable
- [ ] Secrets use `secretRef` (no hardcoded values)
- [ ] Component has been tested in a real agent

---

## Future Enhancements

### Planned Features
- **Component Validation**: JSON schema for each component type
- **Metadata Extensions**: Cost estimates, rate limits, SLA info
- **Smart Recommendations**: Chatbot suggests components based on goal
- **Component Marketplace**: Community-contributed components
- **Versioned APIs**: REST API layer over Git catalog

---

## Support

- **Questions**: Contact the Agent Platform team
- **Bug Reports**: Open an issue in this repository
- **Feature Requests**: Submit via platform team's backlog

---

## License

Internal use only. Property of Enterprise Healthcare Platform Team.

---

**Last Updated**: November 8, 2025  
**Catalog Version**: v1.0.0  
**Total Components**: 12 (2 servers, 3 tools, 3 KBs, 3 LLM profiles, 3 personas)
