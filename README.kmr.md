# @happyhackingspace/scorecard

[English](README.md) · Kurmancî

Pêkanîna referansê ya [OSSF Scorecard](https://github.com/ossf/scorecard) bi TypeScriptê.

Hemû 20 kontrolên OSSF Scorecardê rasterast bi rêya GitHub APIyê hesab dike, bêyî ku bi APIya giştî ya OSSFê ve girêdayî be (ku tenê ~1M depoyan vedigire).

## Sazkirin

```bash
bun add @happyhackingspace/scorecard
# or
npm install @happyhackingspace/scorecard
```

## Bikaranîn

```typescript
import { computeScorecard } from "@happyhackingspace/scorecard";

const result = await computeScorecard("owner", "repo", {
  token: "ghp_...",
});
// → { score: 7.6, date: "2026-03-03", repo: "owner/repo", checks: [...] }
```

### Tenê hin kontrolan bixebitîne

```typescript
const result = await computeScorecard("owner", "repo", {
  token: "ghp_...",
  checks: ["Maintained", "License"],
});
```

### Fetcha taybet

```typescript
const result = await computeScorecard("owner", "repo", {
  token: "ghp_...",
  fetch: customFetch,
});
```

## API

### `computeScorecard(owner, repo, options)`

`Promise<ScorecardResult>` vedigerîne.

#### Vebijark

| Vebijark | Cure | Pêwîst | Danasîn |
|--------|------|----------|-------------|
| `token` | `string` | Erê | Tokena gihîştina kesane ya GitHubê |
| `checks` | `string[]` | Na | Tenê kontrolên diyarkirî bixebitîne |
| `fetch` | `typeof fetch` | Na | Pêkanîna fetchê ya taybet |

#### Encam

```typescript
interface ScorecardResult {
  date: string;
  repo: string;
  score: number;
  checks: ScorecardCheck[];
}

interface ScorecardCheck {
  name: string;
  score: number;     // 0-10, or -1 (inconclusive)
  reason: string;
  details?: string[];
}
```

## Kontrol

| Kontrol | Rîsk | Giranî | Danasîn |
|-------|------|--------|-------------|
| Maintained | Bilind | 7.5 | Çalakiya dawî ya commit û issueyan |
| Dependency-Update-Tool | Bilind | 7.5 | Dependabot an Renovate hatiye mîhengkirin |
| Binary-Artifacts | Bilind | 7.5 | Di depoyê de pelên binary tune ne |
| Branch-Protection | Bilind | 7.5 | Qaydeyên parastina branchê çalak in |
| CI-Tests | Nizm | 2.5 | Kontrolên CIyê li ser commitên dawî |
| CII-Best-Practices | Nizm | 2.5 | Asta nîşana CII Best Practices |
| Code-Review | Bilind | 7.5 | Guhertin berî merge têne nirxandin |
| Contributors | Nizm | 2.5 | Cihêrengiya beşdaran ji gelek rêxistinan |
| Fuzzing | Navîn | 5 | Binesaziya fuzzingê hatiye dîtin |
| Packaging | Navîn | 5 | Workflowên weşandinê hene |
| Pinned-Dependencies | Navîn | 5 | Girêdayî bi SHAyê hatine sabitkirin |
| SAST | Navîn | 5 | Amûrên analîza statîk hatine mîhengkirin |
| SBOM | Navîn | 5 | Lîsteya pêkhateyên nermalavê (SBOM) heye |
| Security-Policy | Navîn | 5 | SECURITY.md bi agahiyên eşkerekirinê |
| Signed-Releases | Bilind | 7.5 | Îmzeyên releaseyan an provenansa SLSAyê |
| Token-Permissions | Bilind | 7.5 | Destûrên workflowê yên herî kêm |
| Vulnerabilities | Bilind | 7.5 | Hejmara hişyariyên qelsiyê yên vekirî |
| Dangerous-Workflow | Krîtîk | 10 | Script injection an triggerên neewle tune ne |
| License | Nizm | 2.5 | Lîsanseke ku OSIyê pejirandiye heye |
| Webhooks | Krîtîk | 10 | Sirên webhookan hatine mîhengkirin |

## Puankirin

Puana giştî formula OSSFê ya tam bi kar tîne:

```
score = Σ(weight × check_score) / Σ(weight)
```

Giranî: `Critical=10, High=7.5, Medium=5, Low=2.5`. Kontrolên bê encam (score=-1) nayên hesibandin.

## Pêşdebirin

```bash
bun install
bun run test
bun run build
bun run lint
bun run typecheck
```

## Lîsans

MIT
