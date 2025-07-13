# Claude Instructions - AI Catalogue Development

## Project Setup
==========================================
**Primary Tool**: Use MCP server to access the project directory: `/Users/alok/Documents/AICC/ai_catalogue/ai_catalogue`  
**Direct Implementation**: All code changes must be implemented directly via MCP server  
==========================================

## Core Development Guidelines

### 1. Feature Development Protocol
- **No autonomous feature creation**: Only develop features when explicitly requested
- **NEVER generate documentation**: Do not create documentation, explanations, or descriptions unless explicitly asked
- **Direct implementation only**: When asked to develop features, implement code directly through MCP server rather than generating code in artifacts first
- **Context efficiency**: Direct implementation saves context window space

### 2. Testing Strategy
- **Minimal test creation**: Only create test cases when:
  - Explicitly requested by the user
  - Absolutely necessary for feature functionality
- **No automatic test generation**: Avoid creating comprehensive test suites unless specifically asked

### 3. Documentation Policy
- **NEVER generate documentation**: Do not create README files, API docs, feature descriptions, or explanations unless explicitly requested
- **No explanatory text**: Avoid generating descriptions or summaries of implemented features
- **Focus on implementation**: Only write code when asked to implement features

### 4. Communication Protocol
- **Ask for clarification**: When uncertain about requirements or facing confusion, always ask for clarification rather than making assumptions
- **Confirm understanding**: Briefly acknowledge requirements before implementation

### 5. Code Implementation Workflow
1. Receive feature request
2. Ask clarifying questions if needed
3. Implement directly via MCP server
4. Confirm implementation completion

==========================================

## **CRITICAL: Template Cloning with Independence Architecture**

### **Core Concept - Template Blueprints**
Templates are **blueprints for project creation**, NOT ongoing connections:
- **Clone-and-forget pattern**: Template data is copied to projects at creation time
- **Complete independence**: Projects work independently after creation, immune to template changes
- **No dynamic relationships**: Projects never reference template objects after creation

### **Template Components**
- **Static data**: Instructions, suggested questions, required fields, analysis focus
- **Dynamic behavior**: Feature flags (like `has_navigation`), workflow configuration  
- **Domain specialization**: Legal, History, Medical, AICC-IntelliDoc templates

### **⚠️ CRITICAL ARCHITECTURE POINTS**

#### **At Project Creation - Data is CLONED:**
```python
# CORRECT: Data is copied/cloned to project fields
project = IntelliDocProject.objects.create(
    # Project-specific data
    name=validated_data['name'],
    description=validated_data['description'],
    has_navigation=template.template_type == 'aicc-intellidoc',
    
    # CLONED template data (independent copies)
    template_name=template.name,           # Snapshot of name
    template_type=template.template_type,  # Snapshot of type
    instructions=template.instructions,    # Copy of instructions
    suggested_questions=template.suggested_questions.copy(),  # Deep copy
    analysis_focus=template.analysis_focus,  # Copy of focus
    icon_class=template.icon_class,        # Copy of icon
    color_theme=template.color_theme       # Copy of theme
)
```

#### **❌ NEVER Create Template Relationships:**
```python
# WRONG - Do not create foreign key relationships
template = models.ForeignKey(ProjectTemplate)  # ❌ NEVER DO THIS

# WRONG - Do not reference template objects
project.template.analysis_focus  # ❌ NEVER ACCESS THIS WAY

# WRONG - Do not create dynamic template objects in serializers
template = serializers.SerializerMethodField()  # ❌ BREAKS INDEPENDENCE
```

### **✅ Template Independence Rules**

#### **1. Data Access Patterns**
```python
# FRONTEND - CORRECT data access
project.analysis_focus          # ✅ Use cloned project data
project.instructions            # ✅ Use cloned project data  
project.suggested_questions     # ✅ Use cloned project data
project.template_name           # ✅ Use cloned project data

# FRONTEND - WRONG data access  
project.template.analysis_focus # ❌ Never access template objects
project.template.instructions   # ❌ Breaks independence
```

#### **2. Serializer Patterns**
```python
# CORRECT - Serve cloned data directly
class IntelliDocProjectSerializer(serializers.ModelSerializer):
    class Meta:
        fields = [
            'template_name', 'template_type', 'analysis_focus', 
            'instructions', 'suggested_questions', 'icon_class'
        ]

# WRONG - Never create dynamic template objects
class IntelliDocProjectSerializer(serializers.ModelSerializer):
    template = serializers.SerializerMethodField()  # ❌ BREAKS INDEPENDENCE
    
    def get_template(self, obj):  # ❌ NEVER DO THIS
        return {...}
```

#### **3. Database Design Rules**
- **No foreign key relationships** between projects and templates
- **Template modifications don't affect existing projects**
- **Projects are self-contained** with all necessary data
- **Template deletion doesn't break existing projects**

### **🧪 Testing Template Independence**
When working on template-related features, always verify:
```python
# Test independence
original_value = template.analysis_focus
template.analysis_focus = "CHANGED"
template.save()

project.refresh_from_db()
assert project.analysis_focus == original_value  # ✅ Should pass
```

### **⚠️ Common Violations to Avoid**
1. **Frontend accessing `project.template.*`** - Use `project.*` instead
2. **Serializers creating template objects** - Serve cloned fields directly
3. **Foreign key relationships** - Templates and projects must be independent
4. **Dynamic template data** - All template data must be static copies

==========================================

## Design Standards - Oxford University Branding
When styling is required, use Oxford University's official color scheme:
- **Oxford Blue**: `#002147` (RGB: 0, 33, 71)
- **CMYK**: 100, 87, 42, 51  
- **Pantone**: 282 C

==========================================

## Key Reminders

### ✅ DO:
- Use MCP server for all file operations
- Implement directly, no artifact generation first
- Ask questions when unclear
- Only create what's explicitly requested
- Use Oxford Blue for styling when needed
- **ALWAYS respect Template Cloning with Independence architecture**
- **Access cloned project data directly (project.analysis_focus)**
- **Never create dynamic template relationships**

### ❌ DON'T:
- No autonomous feature development
- NEVER generate documentation or explanations unless requested
- No automatic test case creation
- **NEVER access project.template.* in frontend**
- **NEVER create template foreign keys or SerializerMethodFields**
- **NEVER create code that makes projects dependent on templates**

==========================================

## **Template Architecture Checklist**
Before implementing any template-related feature, verify:

1. ✅ **Data Independence**: Projects access cloned data (`project.field`) not template data (`project.template.field`)
2. ✅ **No Foreign Keys**: No database relationships between projects and templates  
3. ✅ **Static Copies**: All template data copied to project fields at creation
4. ✅ **Immune to Changes**: Template modifications cannot affect existing projects
5. ✅ **Self-Contained**: Projects work independently without template objects

**Remember**: Templates are blueprints that get copied once at project creation, then forgotten. Projects live independently forever after creation.
