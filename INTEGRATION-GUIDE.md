# Integration Guide for UI Developers

## Quick Start

This guide helps you integrate the Agent Component Library with the React/TypeScript UI.

---

## Repository Overview

**Location**: `/Users/sandeepetta/CascadeProjects/agentbuilder/agent-component-library`

**Git Status**: Initialized and committed (commit: 0061479)

**Version**: v1.0.0

---

## Component Inventory

| Category | Count | Files |
|----------|-------|-------|
| **MCP Servers** | 2 | `mcpServers/*.yaml` |
| **Tools** | 3 | `tools/*.yaml` |
| **Knowledge Bases** | 3 | `knowledgeBases/*.yaml` |
| **LLM Profiles** | 3 | `llm-profiles/*.yaml` |
| **Personas** | 3 | `personas/*.yaml` |
| **Total** | **14** | |

---

## Integration Options

### Option 1: Use catalog-index.json (Recommended for MVP)

The `catalog-index.json` file provides a quick API-like structure:

```typescript
import catalogIndex from './agent-component-library/catalog-index.json';

// Access components
const tools = catalogIndex.components.tools;
const mcpServers = catalogIndex.components.mcpServers;

// Display in UI
tools.forEach(tool => {
  console.log(tool.displayName); // "Patient Lookup"
  console.log(tool.dependsOnServer); // "urn:enterprise:mcp:ehr-server:v1"
});
```

**Pros**: 
- No YAML parsing needed
- Fast to implement
- Works offline

**Cons**: 
- Must manually update index when adding components

---

### Option 2: Parse YAML Files Dynamically

Use a YAML parser to read component files at runtime:

```typescript
import yaml from 'js-yaml';
import fs from 'fs';

function loadComponent(filePath: string) {
  const fileContent = fs.readFileSync(filePath, 'utf8');
  
  // Extract metadata from comments
  const metadata = extractMetadata(fileContent);
  
  // Parse YAML
  const yamlContent = yaml.load(fileContent);
  
  return { metadata, template: yamlContent };
}
```

**Pros**: 
- Always in sync with files
- No manual index maintenance

**Cons**: 
- Requires YAML parsing library
- More complex implementation

---

## Critical Data Structures

### Tool with Dependency
```typescript
interface Tool {
  id: string;
  urn: string;
  displayName: string;
  description?: string;
  dependsOnServer: string; // URN of MCP server
  category: string;
  tags: string[];
  toolTemplate: {
    identity: { urn: string };
    name: string;
    description: string;
    mcp: {
      serverRef: { urn: string };
      toolName: string;
    };
    // ... other fields
  };
}
```

### Dependency Resolution Algorithm
```typescript
function resolveToolDependencies(
  selectedTools: Tool[],
  mcpServerCatalog: MCPServer[]
): MCPServer[] {
  const requiredServerUrns = new Set(
    selectedTools.map(tool => tool.dependsOnServer)
  );
  
  return mcpServerCatalog.filter(server => 
    requiredServerUrns.has(server.urn)
  );
}
```

---

## UI Component Mapping

### From Catalog → To UI Display

```typescript
// Example: Tools Multi-Select
<MultiSelect
  label="Select Tools"
  options={catalogIndex.components.tools.map(tool => ({
    value: tool.id,
    label: tool.displayName,
    description: tool.description,
    badge: tool.category,
    icon: getCategoryIcon(tool.category)
  }))}
  onChange={(selected) => {
    // Auto-resolve dependencies
    const selectedTools = tools.filter(t => selected.includes(t.id));
    const requiredServers = resolveToolDependencies(selectedTools, mcpServers);
    
    // Update state
    setSelectedTools(selectedTools);
    setAutoIncludedServers(requiredServers);
    
    // Show notification
    if (requiredServers.length > 0) {
      showNotification(
        `Auto-included ${requiredServers.length} MCP server(s)`
      );
    }
  }}
/>
```

---

## YAML Assembly Logic

### Building the Final Agent CRD

```typescript
import yaml from 'js-yaml';

function assembleAgentCRD(wizardState: WizardState): string {
  const agentCRD = {
    apiVersion: "agents.enterprise.com/v1alpha9",
    kind: "Agent",
    metadata: {
      name: wizardState.agentName,
      namespace: "healthcare-dev"
    },
    spec: {
      schemaVersion: "v1alpha9",
      
      // User-provided text
      identity: {
        displayName: wizardState.displayName,
        urn: generateUrn(wizardState.agentName),
      },
      goal: wizardState.goal,
      backstory: wizardState.generatedBackstory,
      systemPrompt: wizardState.generatedSystemPrompt,
      
      // Selected from catalog
      persona: wizardState.selectedPersona?.personaTemplate,
      llm: wizardState.selectedLLMProfile?.llmTemplate,
      
      // Multi-select with dependency resolution
      tools: wizardState.selectedTools.map(t => t.toolTemplate),
      mcpServers: resolveToolDependencies(
        wizardState.selectedTools,
        mcpServerCatalog
      ).map(s => ({
        identity: s.identity,
        url: s.url,
        protocol: s.protocol,
        authentication: s.authentication
      })),
      
      knowledgeBases: wizardState.selectedKnowledgeBases.map(kb => kb.kbTemplate),
      
      // Sensible defaults for other sections
      behavior: getDefaultBehavior(),
      rag: getDefaultRAG(),
      security: getDefaultSecurity(),
      ops: getDefaultOps(),
      telemetry: getDefaultTelemetry()
    }
  };
  
  return yaml.dump(agentCRD, { indent: 2, lineWidth: -1 });
}
```

---

## Mock Data for Development

If you don't want to read files during development, use the `catalog-index.json`:

```typescript
// In your React app
import catalogData from '../agent-component-library/catalog-index.json';

// Create mock state
const mockWizardState: WizardState = {
  agentName: "test-agent",
  displayName: "Test Agent",
  goal: "Test goal",
  selectedPersona: catalogData.components.personas[0],
  selectedLLMProfile: catalogData.components.llmProfiles[0],
  selectedTools: [catalogData.components.tools[0]],
  selectedKnowledgeBases: [catalogData.components.knowledgeBases[0]],
  // ... rest
};
```

---

## Component Display Examples

### 1. LLM Profile Selector
```tsx
<RadioGroup label="Choose LLM Profile">
  {llmProfiles.map(profile => (
    <RadioCard
      key={profile.id}
      value={profile.id}
      title={profile.displayName}
      description={profile.description}
      badge={`Temp: ${profile.temperature}`}
    />
  ))}
</RadioGroup>
```

### 2. Tools Multi-Select with Grouping
```tsx
<CheckboxGroup label="Select Tools">
  {Object.entries(groupByServer(tools)).map(([serverName, serverTools]) => (
    <CheckboxSection
      key={serverName}
      header={`From: ${serverName}`}
      items={serverTools.map(tool => ({
        id: tool.id,
        label: tool.displayName,
        description: tool.description
      }))}
    />
  ))}
</CheckboxGroup>
```

### 3. Dependency Notification
```tsx
// When user selects tools
{autoIncludedServers.length > 0 && (
  <Alert variant="info">
    <InfoIcon />
    <span>
      Automatically included {autoIncludedServers.length} MCP server(s):
      {autoIncludedServers.map(s => s.displayName).join(', ')}
    </span>
  </Alert>
)}
```

---

## Testing the Integration

### Test Case 1: Single Tool Selection
1. User selects "Patient Lookup"
2. UI should auto-include "EHR Integration Server"
3. Final YAML should have 1 tool, 1 MCP server

### Test Case 2: Multiple Tools, Same Server
1. User selects "Patient Lookup" + "Care Plan Manager"
2. Both depend on EHR server
3. Final YAML should have 2 tools, 1 MCP server (no duplication)

### Test Case 3: Tools from Different Servers
1. User selects "Patient Lookup" + "Appointment Scheduler"
2. First depends on EHR, second on Scheduling
3. Final YAML should have 2 tools, 2 MCP servers

---

## File Paths Reference

```typescript
const CATALOG_PATHS = {
  root: '/agent-component-library',
  index: '/agent-component-library/catalog-index.json',
  mcpServers: '/agent-component-library/mcpServers',
  tools: '/agent-component-library/tools',
  knowledgeBases: '/agent-component-library/knowledgeBases',
  llmProfiles: '/agent-component-library/llm-profiles',
  personas: '/agent-component-library/personas'
};
```

---

## Next Steps for UI Development

1. **Setup**: Copy or clone `agent-component-library` into your React project
2. **Data Loading**: Import `catalog-index.json` or set up YAML parsing
3. **State Management**: Create Zustand/Context store with `WizardState`
4. **UI Components**: Build selection cards, radio groups, checkboxes
5. **Dependency Logic**: Implement `resolveToolDependencies()` function
6. **YAML Assembly**: Implement `assembleAgentCRD()` function
7. **Preview**: Display final YAML with syntax highlighting
8. **Export**: Add Copy/Download/Deploy buttons

---

## Support Files

- **README.md**: Complete catalog documentation
- **catalog-index.json**: Quick-access programmatic index
- **.gitignore**: Git ignore rules
- **INTEGRATION-GUIDE.md**: This file

---

## Questions?

Refer to the main `README.md` for detailed component specifications and examples.

---

**Last Updated**: November 8, 2025  
**For**: Agent Builder Wizard React UI Integration
