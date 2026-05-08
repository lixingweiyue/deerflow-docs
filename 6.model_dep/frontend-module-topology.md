# 前端模块依赖拓扑

```mermaid
---
title: 前端模块依赖拓扑
---
%% 前端是一个 Next.js 16 应用，使用 @/ 路径别名指向 ./src/
%% 关键架构特性：
%%   - core/ 包含所有业务逻辑（API 客户端、状态管理）
%%   - components/ 渲染 UI，从 core/ 导入数据
%%   - core/config 是后端 URL 的唯一真实来源
%%   - core/threads/hooks.ts 是耦合度最高的模块（8 个子模块依赖）

graph TB
    %% ===== 样式 =====
    classDef page fill:#1565c0,stroke:#0d47a1,stroke-width:2px,color:#fff
    classDef component fill:#f57c00,stroke:#e65100,stroke-width:2px,color:#fff
    classDef core fill:#1a73e8,stroke:#0d47a1,stroke-width:2px,color:#fff
    classDef coreapi fill:#0097a7,stroke:#006064,stroke-width:2px,color:#fff
    classDef lib fill:#424242,stroke:#212121,stroke-width:2px,color:#fff
    classDef thirdparty fill:#2e7d32,stroke:#1b5e20,stroke-width:2px,color:#fff,stroke-dasharray:4 4
    classDef env fill:#37474f,stroke:#263238,stroke-width:2px,color:#fff,stroke-dasharray:3 3
    classDef server fill:#6a1b9a,stroke:#4a148c,stroke-width:2px,color:#fff

    %% ===== 第 0 层：外部/第三方 =====
    subgraph ThirdParty["第三方依赖（package.json）"]
        Next["next · react · react-dom"]:::thirdparty
        LangGraphSDK["@langchain/langgraph-sdk<br/>useStream · Client"]:::thirdparty
        TanQuery["@tanstack/react-query<br/>useQuery · useMutation"]:::thirdparty
        BetterAuth["better-auth"]:::thirdparty
        Sonner["sonner"]:::thirdparty
        Radix["@radix-ui/*（17 个包）<br/>Avatar · Dialog · DropdownMenu<br/>Select · Tabs · Tooltip ..."]:::thirdparty
        CodeMirror["@uiw/react-codemirror<br/>@codemirror/lang-* (6)"]:::thirdparty
        XYFlow["@xyflow/react"]:::thirdparty
        Motion["motion · gsap"]:::thirdparty
        Tailwind["tailwindcss v4<br/>tw-animate-css<br/>clsx · tailwind-merge"]:::thirdparty
    end

    %% ===== 第 1 层：配置与环境 =====
    subgraph ConfigLayer["配置层"]
        Env["env.js<br/>t3-env 模式<br/>NEXT_PUBLIC_* 变量"]:::env
        CoreConfig["core/config/index<br/>🌸 URL 解析中心<br/>getBackendBaseURL()<br/>getLangGraphBaseURL()"]:::core
    end

    Env -->|"读取"| CoreConfig

    %% ===== 第 2 层：核心业务逻辑 =====
    subgraph CoreLayer["核心业务逻辑层（core/）"]

        subgraph API["API 客户端（core/*/api.ts）"]
            ThreadsAPI["threads/hooks<br/>🌸 耦合度最高的模块<br/>useThreadStream · useThreads<br/>sendMessage · submit"]:::core
            ThreadsTypes["threads/types<br/>AgentThread · AgentThreadState"]:::core
            ThreadsUtils["threads/utils<br/>textOfMessage"]:::core
            ModelsAPI["models/api + hooks<br/>loadModels · useModels"]:::coreapi
            SkillsAPI["skills/api + hooks<br/>loadSkills · useEnableSkill"]:::coreapi
            MemoryAPI["memory/api + hooks<br/>loadMemory · useMemory"]:::coreapi
            MCPAPI["mcp/api + hooks<br/>loadMCPConfig · useMCPConfig"]:::coreapi
            AgentsAPI["agents/api + hooks<br/>listAgents · useAgents"]:::coreapi
            UploadsAPI["uploads/api + hooks<br/>uploadFiles · useUploads"]:::coreapi
            ArtifactsAPI["artifacts/hooks<br/>useArtifactContent"]:::coreapi
            SettingsAPI["settings/hooks<br/>useLocalSettings · useThreadSettings"]:::core
            Messaging["messages/utils<br/>FileInMessage · groupMessages"]:::core
            Notification["notification/hooks<br/>useNotification"]:::core
            Tasks["tasks/context<br/>useUpdateSubtask"]:::core
            StreamDown["streamdown<br/>流式 Markdown 解析器"]:::core
            I18n["i18n/hooks · context<br/>useI18n · I18nProvider"]:::core
        end

        subgraph Subdirs["API 子目录"]
            MA["models<br/>api + hooks + types"]:::coreapi
            SA["skills<br/>api + hooks + type"]:::coreapi
            MmA["memory<br/>api + hooks + types"]:::coreapi
            MCPA["mcp<br/>api + hooks + types"]:::coreapi
            AA["agents<br/>api + hooks + types"]:::coreapi
            UA["uploads<br/>api + hooks + types"]:::coreapi
            ArtA["artifacts<br/>hooks + loader + utils"]:::coreapi
        end

        %% 核心数据流
        ThreadsAPI --> CoreConfig
        ThreadsAPI --> LangGraphSDK
        ThreadsAPI --> TanQuery
        ThreadsAPI --> I18n
        ThreadsAPI --> Notification
        ThreadsAPI --> SettingsAPI
        ThreadsAPI --> UploadsAPI
        ThreadsAPI --> Tasks
        ThreadsAPI --> Messaging
        ThreadsTypes --> LangGraphSDK
        ThreadsUtils --> LangGraphSDK

        ModelsAPI --> CoreConfig
        ModelsAPI --> TanQuery
        SkillsAPI --> CoreConfig
        SkillsAPI --> TanQuery
        MemoryAPI --> CoreConfig
        MemoryAPI --> TanQuery
        MCPAPI --> CoreConfig
        MCPAPI --> TanQuery
        AgentsAPI --> CoreConfig
        AgentsAPI --> TanQuery
        UploadsAPI --> CoreConfig
        ArtifactsAPI --> TanQuery
        ArtifactsAPI --> LangGraphSDK
        SettingsAPI --> CoreConfig
    end

    %% ===== 第 3 层：组件 =====
    subgraph ComponentLayer["组件层（components/）"]

        subgraph Workspace["工作区组件"]
            ChatPageUI["workspace/chats/*<br/>ChatBox · useSpecificChatMode<br/>useThreadChat"]:::component
            MessageUI["workspace/messages/*<br/>MessageList · MessageGroup<br/>MessageListItem · MarkdownContent<br/>Skeleton · SubtaskCard"]:::component
            InputUI["workspace/input-box<br/>InputBox"]:::component
            SideBar["workspace/workspace-sidebar<br/>WorkspaceSidebar"]:::component
            ArtifactsUI["workspace/artifacts/*<br/>ArtifactFileDetail<br/>ArtifactFileList · ArtifactTrigger"]:::component
            TitleUI["workspace/thread-title"]:::component
            TodoUI["workspace/todo-list"]:::component
            TokenUI["workspace/token-usage-indicator"]:::component
            WelcomeUI["workspace/welcome"]:::component
            AgentsUI["workspace/agents/*<br/>AgentCard · AgentGallery"]:::component
            CmdPalette["workspace/command-palette"]:::component
            SettingsDialog["workspace/settings/*<br/>12 个设置文件"]:::component
            ExportUI["workspace/export-trigger"]:::component
            CodeEditor["workspace/code-editor"]:::component
            NavMenu["workspace/workspace-nav-menu"]:::component
            RecentChats["workspace/recent-chat-list"]:::component
        end

        subgraph AIElements["AI 元素组件"]
            PromptInput["ai-elements/prompt-input"]:::component
            MessageUIElement["ai-elements/message"]:::component
            ArtifactElement["ai-elements/artifact"]:::component
            CoT["ai-elements/chain-of-thought"]:::component
            Reasoning["ai-elements/reasoning"]:::component
            Suggestion["ai-elements/suggestion"]:::component
            TaskUI["ai-elements/task"]:::component
            ToolsBar["ai-elements/toolbar"]:::component
            ModelSelector["ai-elements/model-selector"]:::component
            WebPreview["ai-elements/web-preview"]:::component
            CodeBlock["ai-elements/code-block"]:::component
        end

        subgraph UI["可复用 UI 组件（45 个文件）"]
            Button_["ui/button · badge · card"]:::component
            Dialog_["ui/dialog · sheet · hover-card"]:::component
            Sidebar_["ui/sidebar"]:::component
            Select_["ui/select · tabs · toggle"]:::component
            ScrollArea_["ui/scroll-area · resizable"]:::component
            Animations["ui/aurora-text · galaxy<br/>shine-border · spotlight-card<br/>flickering-grid · number-ticker"]:::component
            Terminal_["ui/terminal"]:::component
        end

        Shared["query-client-provider<br/>theme-provider"]:::lib
    end

    %% ===== 第 4 层：库与工具 =====
    subgraph Library["库层（lib/）"]
        Utils["lib/utils<br/>cn() · externalLinkClass"]:::lib
        IME["lib/ime"]:::lib
    end

    %% ===== 第 5 层：服务端 =====
    subgraph ServerLayer["服务端层（server/）"]
        BetterAuthServer["server/better-auth<br/>client · config · server"]:::server
    end

    %% ===== 第 6 层：页面（App Router） =====
    subgraph Pages["页面层（app/ — App Router）"]
        RootLayout["app/layout.tsx<br/>根布局"]:::page

        WorkspacePage["app/workspace/page<br/>工作区入口"]:::page
        WorkspaceLayout["app/workspace/layout.tsx<br/>工作区布局"]:::page
        ChatPage["app/workspace/chats/<br/>[thread_id]/page<br/>🌸 主聊天页面"]:::page
        AgentGalleryPage["app/workspace/agents/page<br/>Agent 画廊"]:::page
        AgentNewPage["app/workspace/agents/new/page<br/>创建 Agent"]:::page
        AgentChatPage["app/workspace/agents/<br/>[agent_name]/chats/<br/>[thread_id]/page"]:::page

        AuthRoute["app/api/auth/[...all]<br/>better-auth 处理器"]:::page
        MemoryRoute["app/api/memory/*<br/>反向代理到网关"]:::page

        MockModels["mock/api/models"]:::page
        MockThreads["mock/api/threads/search"]:::page
    end

    %% ===== 依赖流 =====

    %% 页面 → 组件
    ChatPage --> ChatPageUI
    ChatPage --> MessageUI
    ChatPage --> InputUI
    ChatPage --> ArtifactsUI
    ChatPage --> TitleUI
    ChatPage --> TodoUI
    ChatPage --> TokenUI
    ChatPage --> WelcomeUI
    ChatPage --> WorkspaceLayout
    ChatPage --> PromptInput

    AgentGalleryPage --> AgentsUI
    AgentNewPage --> AgentsUI

    WorkspaceLayout --> SideBar
    WorkspaceLayout --> CmdPalette
    WorkspaceLayout --> Shared
    RootLayout --> Shared

    %% 组件 → 核心（数据流）
    ChatPageUI --> ThreadsAPI
    ChatPageUI --> ModelsAPI

    MessageUI --> ThreadsTypes
    MessageUI --> SettingsAPI
    MessageUI --> StreamDown

    InputUI --> UploadsAPI
    InputUI --> SettingsAPI
    InputUI --> AgentsAPI
    InputUI --> ThreadsAPI
    InputUI --> PromptInput

    ArtifactsUI --> ArtifactsAPI
    ArtifactsUI --> ThreadsTypes

    TitleUI --> ThreadsTypes
    TodoUI --> ThreadsTypes
    TokenUI --> ThreadsTypes
    SettingsDialog --> SettingsAPI

    CmdPalette --> ThreadsAPI
    RecentChats --> ThreadsAPI

    %% 组件 → 库
    WorkspaceLayout --> Utils
    ChatPage --> Utils
    InputUI --> Utils
    SideBar --> Utils

    %% 组件 → UI 构建块
    ChatPageUI --> Radix
    MessageUI --> CodeMirror
    MessageUI --> Motion
    MessageUI --> XYFlow
    SideBar --> Radix
    InputUI --> Radix
    CmdPalette --> Radix

    %% 核心 → 第三方
    ThreadsAPI --> Sonner
    ThreadsAPI --> TanQuery
    ModelsAPI --> TanQuery
    ThreadsAPI --> LangGraphSDK
    MemoryAPI --> TanQuery

    %% 服务端 → 认证
    AuthRoute --> BetterAuthServer

    %% 配置
    CoreConfig --> Env

    %% ===== 图例 =====
    subgraph Legend["图例"]
        L1["页面 (App Router)"]:::page
        L2["组件"]:::component
        L3["核心业务逻辑"]:::core
        L4["API 客户端"]:::coreapi
        L5["工具库"]:::lib
        L6["服务端代码"]:::server
        L7["配置/环境"]:::env
        L8["第三方库"]:::thirdparty
    end
```
