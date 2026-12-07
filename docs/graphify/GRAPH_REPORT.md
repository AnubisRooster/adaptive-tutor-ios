# Graph Report - adaptive-tutor-ios  (2026-12-07)

## Corpus Check
- 136 files · ~133,980 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 6 file(s) not represented in the graph (top: (none) 4, .jsonl 1, .xcscheme 1)

## Summary
- 734 nodes · 1872 edges · 39 communities (33 shown, 6 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS · INFERRED: 5 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- learn.tsx
- ingest.tsx
- LearnScreen()
- data.ts
- openrouter.ts
- gamify.ts
- package.json
- expo
- setup.tsx
- search.test.tsx
- settings.tsx
- dependencies
- adaptive.test.ts
- quiz-gen.ts
- quiz.tsx
- llm.ts
- adaptive.ts
- expo-secure-store
- settings.test.tsx
- SetupScreen()
- graph.ts
- subtopics-gen.ts
- scripts
- quiz.test.tsx
- updateStudentOndeviceModel()
- KnowledgeGraphView.tsx
- getMastery()
- curriculum-gen.ts
- orchestrator.ts
- tsconfig.json
- subtopic-nav.ts
- eslint.config.js
- jest
- drizzle-kit
- expo-constants@~56.0.18

## God Nodes (most connected - your core abstractions)
1. `SettingsScreen()` - 44 edges
2. `LearnScreen()` - 42 edges
3. `getStudent()` - 33 edges
4. `VoiceScreen()` - 25 edges
5. `react` - 25 edges
6. `getActiveStudentId()` - 23 edges
7. `SetupScreen()` - 22 edges
8. `resolveLlmConfigById()` - 22 edges
9. `getTopic()` - 21 edges
10. `QuizScreen()` - 20 edges

## Surprising Connections (you probably didn't know these)
- `openModelPicker()` --calls--> `fetchModelCatalog()`  [EXTRACTED]
  app/learn.tsx → lib/openrouter.ts
- `RootLayout()` --calls--> `seedBuiltinCurriculum()`  [EXTRACTED]
  app/_layout.tsx → lib/seed.ts
- `handleUnlock()` --calls--> `authenticateWithBiometrics()`  [EXTRACTED]
  app/_layout.tsx → lib/biometric.ts
- `KnowledgeMapScreen()` --calls--> `getStudent()`  [EXTRACTED]
  app/graph.tsx → lib/data.ts
- `KnowledgeMapScreen()` --calls--> `listSubjects()`  [EXTRACTED]
  app/graph.tsx → lib/data.ts

## Import Cycles
- None detected.

## Communities (39 total, 6 thin omitted)

### Community 0 - "learn.tsx"
Cohesion: 0.06
Nodes (57): COLORS, ProfilesScreen(), handleCreate(), selectStudent(), styles, styles, BLOOM_NAMES, ChatBubble() (+49 more)

### Community 1 - "ingest.tsx"
Cohesion: 0.08
Nodes (43): IngestScreen(), handleCreateCourse(), handleIngest(), handleProgress(), refreshSubjects(), selectSubject(), styles, Tab (+35 more)

### Community 2 - "LearnScreen()"
Cohesion: 0.07
Nodes (47): LearnScreen(), loadRecentMessages(), markNextTaught(), onSend(), openModelPicker(), streamTutor(), switchProfile(), updateLastAssistant() (+39 more)

### Community 3 - "data.ts"
Cohesion: 0.07
Nodes (24): db, expo, Achievement, achievements, gaps, KnowledgeChunk, knowledgeChunks, Message (+16 more)

### Community 4 - "openrouter.ts"
Cohesion: 0.10
Nodes (23): loadModels(), validateAndSave(), buildBody(), buildHeaders(), ChatOpts, fetchModelCatalog(), normalizeModel(), OPENROUTER_BASE (+15 more)

### Community 5 - "gamify.ts"
Cohesion: 0.15
Nodes (23): addXp(), countClearedGaps(), countMasteredTopics(), grantAchievement(), listAchievements(), listTouchedSubjectIds(), setStreak(), awardForGrade() (+15 more)

### Community 6 - "package.json"
Cohesion: 0.10
Nodes (27): devDependencies, eslint@^9.39.4, jest@~29.7.0, jest-expo@~56.0.5, prettier@^3.8.4, @react-native/jest-preset@^0.86.0, react-test-renderer@^19.2.3, test-renderer@^1.2.0 (+19 more)

### Community 7 - "expo"
Cohesion: 0.07
Nodes (26): backgroundColor, backgroundImage, foregroundImage, monochromeImage, adaptiveIcon, package, predictiveBackGestureEnabled, expo (+18 more)

### Community 8 - "setup.tsx"
Cohesion: 0.12
Nodes (21): startDownload(), DownloadState, startDownload(), styles, ActiveDownload, deleteModel(), downloadModel(), DownloadProgress (+13 more)

### Community 9 - "search.test.tsx"
Cohesion: 0.13
Nodes (19): SearchScreen(), getAllTopics(), listChunks(), retrieveContext(), RetrievedChunk, scoreBm25(), scoreCorpus(), searchChunks() (+11 more)

### Community 10 - "settings.tsx"
Cohesion: 0.15
Nodes (22): DownloadState, formatHour(), SettingsScreen(), adjustHour(), cancelDownload(), handleReminderToggle(), handleSpeakRepliesToggle(), styles (+14 more)

### Community 11 - "dependencies"
Cohesion: 0.08
Nodes (25): dependencies, babel-preset-expo@~56.0.0, drizzle-orm@^0.45.2, expo@~56.0.12, expo-file-system@^56.0.8, expo-linking@~56.0.14, expo-router@~56.2.11, expo-secure-store@~56.0.4 (+17 more)

### Community 12 - "adaptive.test.ts"
Cohesion: 0.14
Nodes (17): Gap, mastery, Mastery, Subject, Topic, buildGradeMessages(), SubtopicProgressEntry, TONE_GUIDE (+9 more)

### Community 13 - "quiz-gen.ts"
Cohesion: 0.16
Nodes (15): gradeFormat, LlmConfig, PREVIEW_QUESTIONS, PREVIEW_TOPICS, STOPWORDS, TutorMode, quizFormat, CurriculumDraftSchema (+7 more)

### Community 14 - "quiz.tsx"
Cohesion: 0.28
Nodes (16): Phase, QuizScreen(), nextQuestion(), startSession(), submitAnswer(), SCORE_COLOR(), SessionResult, styles (+8 more)

### Community 15 - "llm.ts"
Cohesion: 0.14
Nodes (12): chatOnce(), ChatOpts, LlmProvider, resolveLlmConfig(), streamStructured(), onDeviceChatOnce(), onDeviceChatStream(), mockChat (+4 more)

### Community 16 - "adaptive.ts"
Cohesion: 0.19
Nodes (12): KnowledgeMapScreen(), styles, KnowledgeGraphView(), ApplyGradeResult, NextStep, recommendStartTopic(), selectNextTopic(), deleteSubject() (+4 more)

### Community 17 - "expo-secure-store"
Cohesion: 0.18
Nodes (15): RootLayout(), handleUnlock(), handleBiometricToggle(), authenticateWithBiometrics(), getBiometricLockEnabled(), isBiometricAvailable(), setBiometricLockEnabled(), expo-local-authentication@~56.0.4 (+7 more)

### Community 18 - "settings.test.tsx"
Cohesion: 0.18
Nodes (13): removeKey(), deleteApiKey(), getApiKey(), setApiKey(), storeKey(), mockGetKey, mockHasConsent, mockSetKey (+5 more)

### Community 19 - "SetupScreen()"
Cohesion: 0.23
Nodes (13): handleCloudConsentToggle(), SetupScreen(), finish(), skip(), toggleConsent(), cloudConsentKey(), grantCloudConsent(), hasCloudConsent() (+5 more)

### Community 21 - "graph.ts"
Cohesion: 0.24
Nodes (11): buildTopicGraph(), GraphEdge, GraphMasteryInput, GraphNode, GraphTopicInput, jsonEscape(), MasteryBand, masteryBand() (+3 more)

### Community 22 - "subtopics-gen.ts"
Cohesion: 0.29
Nodes (10): getTopicSubtopics(), setTopicSubtopics(), Subtopic, contextBlock(), ensureSubtopicsCached(), extractFirstJsonObject(), generateSubtopics(), parseStructuredJson() (+2 more)

### Community 23 - "scripts"
Cohesion: 0.17
Nodes (12): scripts, android, format, ios, lint, metadata:pull, metadata:push, start (+4 more)

### Community 24 - "quiz.test.tsx"
Cohesion: 0.18
Nodes (10): APPLY_RESULT, GAMIFY_RESULT, GRADE, mockApply, mockAward, mockGenerate, mockGrade, mockResolve (+2 more)

### Community 25 - "updateStudentOndeviceModel()"
Cohesion: 0.24
Nodes (10): selectModel(), handleDeleteModel(), saveOrModel(), selectOndeviceModel(), switchProvider(), selectOndeviceModel(), validateAndSave(), updateStudentModel() (+2 more)

### Community 26 - "KnowledgeGraphView.tsx"
Cohesion: 0.24
Nodes (7): GRAPH_HTML, Props, styles, CYTOSCAPE_MIN_JS, buildGraphHtml(), react-native-webview@13.16.1, react-native-webview

### Community 27 - "getMastery()"
Cohesion: 0.36
Nodes (10): applyGrade(), clamp(), addGap(), clearGapsForTopic(), getMastery(), markSubtopicQuizzed(), now(), touchStudent() (+2 more)

### Community 28 - "curriculum-gen.ts"
Cohesion: 0.33
Nodes (7): curriculumFormat, curriculumMessages(), generateCurriculumDraft(), parseCurriculumDraft(), LlmMessage, CurriculumDraft, VALID_DRAFT

### Community 29 - "orchestrator.ts"
Cohesion: 0.31
Nodes (8): getSubject(), listOpenGaps(), buildTutorTurn(), BuiltTurn, ChatTurnInput, buildTutorSystemPrompt(), Focus, masteryBand()

### Community 30 - "tsconfig.json"
Cohesion: 0.22
Nodes (8): expo/tsconfig.base, compilerOptions, paths, strict, types, exclude, extends, include

### Community 31 - "subtopic-nav.ts"
Cohesion: 0.39
Nodes (6): allQuizzed(), findNextSubtopic(), ProgressMap, SubtopicItem, SubtopicProgressEntry, items

### Community 32 - "eslint.config.js"
Cohesion: 0.29
Nodes (6): expoConfig, prettier, eslint-config-expo@^56.0.4, eslint-config-prettier@^10.1.8, eslint-config-expo, eslint-config-prettier

### Community 33 - "jest"
Cohesion: 0.40
Nodes (5): jest, moduleNameMapper, preset, setupFilesAfterEnv, transformIgnorePatterns

## Knowledge Gaps
- **1 isolated node(s):** `expo/tsconfig.base`
  These have ≤1 connection - possible missing edges. (Counts symbols only; 279 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **6 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `react` connect `learn.tsx` to `ingest.tsx`, `LearnScreen()`, `package.json`, `setup.tsx`, `search.test.tsx`, `settings.tsx`, `dependencies`, `quiz.tsx`, `adaptive.ts`, `settings.test.tsx`, `quiz.test.tsx`, `KnowledgeGraphView.tsx`?**
  _High betweenness centrality (0.063) - this node is a cross-community bridge._
- **What connects `expo/tsconfig.base` to the rest of the system?**
  _1 weakly-connected nodes found - possible missing edges._
- **Should `learn.tsx` be split into smaller, more focused modules?**
  _Cohesion score 0.05745814307458143 - nodes in this community are weakly interconnected._
- **Why does `expo-router` connect `learn.tsx` to `ingest.tsx`, `LearnScreen()`, `package.json`, `setup.tsx`, `search.test.tsx`, `settings.tsx`, `dependencies`, `quiz.tsx`, `adaptive.ts`, `quiz.test.tsx`?**
  _High betweenness centrality (0.040) - this node is a cross-community bridge._
- **Should `ingest.tsx` be split into smaller, more focused modules?**
  _Cohesion score 0.07532467532467532 - nodes in this community are weakly interconnected._
- **Why does `getStudent()` connect `quiz.tsx` to `learn.tsx`, `LearnScreen()`, `data.ts`, `gamify.ts`, `setup.tsx`, `search.test.tsx`, `settings.tsx`, `quiz-gen.ts`, `llm.ts`, `adaptive.ts`, `SetupScreen()`, `orchestrator.ts`?**
  _High betweenness centrality (0.038) - this node is a cross-community bridge._
- **Should `LearnScreen()` be split into smaller, more focused modules?**
  _Cohesion score 0.06568832983927324 - nodes in this community are weakly interconnected._