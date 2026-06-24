# Guía de estilos de código — Editor colaborativo

## Estructura de carpetas (Etapa 1)

```
collab-editor/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   └── globals.css
│   ├── components/
│   │   ├── editor/
│   │   │   ├── Editor.tsx
│   │   │   ├── Toolbar.tsx
│   │   │   └── ToolbarButton.tsx
│   │   └── ui/                 # componentes genéricos reutilizables
│   ├── hooks/
│   │   └── useEditorStorage.ts
│   ├── lib/
│   │   └── editor-config.ts    # config de extensiones de Tiptap
│   └── types/
│       └── editor.ts
├── .eslintrc.json
├── .prettierrc
├── tsconfig.json
└── package.json
```

## Convenciones de nombres

| Tipo                  | Convencion                    | Ejemplo                           |
| :---------------------| :-----------------------------| :---------------------------------|
| Components            | PascalCase                    | `Toolbar.tsx`, `EditorCanvas.tsx` |
| Hooks                 | camelCase con prefijo `use`   | `useEditorStorage.ts`             |
| Funciones/Variables   | camelCase                     | `getDocumentContent()`            |
| Tipos/Interfaces      | PascalCase con prefijo descr. | `EditorState`, `DocumentPayLoad`  |
| Global Consts         | UPPER_SNAKE_CASE              | `STORAGE_KEY`                     |
| No-Components         | kebab-case                    | `editor-config.ts`                |

## TypeScript

* strict: true en tsconfig.json desde el día 1 (no lo postergues, después duele más)
* Evita any; si no sabes el tipo todavía, usa unknown y refina
* Define tipos explícitos para props de componentes, incluso si parecen obvios
* Prefiere type para props/uniones simples, interface para objetos que pueden extenderse

```typescript
// types/editor.ts
export interface DocumentContent {
  id: string;
  title: string;
  content: string; // HTML serializado de Tiptap
  updatedAt: string;
}
type ToolbarAction = 'bold' | 'italic' | 'heading' | 'bulletList';
```

## ESLint + Prettier

`.eslintrc.json` mínimo razonable:
```json
{
  "extends": ["next/core-web-vitals", "next/typescript"],
  "rules": {
    "no-unused-vars": "warn",
    "@typescript-eslint/no-explicit-any": "warn"
  }
}
```
`.prettierrc`:
```json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 80
}
```

## Componentes React

* Un componente por archivo
* Componentes funcionales con function, no const Component = () => (más fácil de leer en stack traces)
* Props desestructuradas en la firma, no dentro del cuerpo

```typescript
interface ToolbarButtonProps {
  active: boolean;
  onClick: () => void;
  label: string;
}

export function ToolbarButton({ active, onClick, label }: ToolbarButtonProps) {
  return (
    <button
      onClick={onClick}
      className={active ? 'toolbar-btn--active' : 'toolbar-btn'}
    >
      {label}
    </button>
  );
}
```

## Estilos (dark mode por defecto)

Usaremos Tailwind. Define la paleta en globals.css con variables CSS para no hardcodear colores por todo el código:
```css
:root {
  --bg-primary: #1a1a1a;
  --bg-secondary: #242424;
  --text-primary: #e4e4e7;
  --text-secondary: #a1a1aa;
  --accent: #6366f1;
  --border: #3f3f46;
}
```

Convención: nunca usar colores hex directos en componentes — siempre clases de Tailwind mapeadas a estas variables (`bg-zinc-900`, `text-zinc-200`, etc.) o las variables CSS directamente.

## Commits (si usas git, que deberías)

Conventional commits, simple:
```git
feat: agregar toolbar básica al editor
fix: corregir guardado en localStorage
refactor: extraer lógica de extensiones a editor-config
```
