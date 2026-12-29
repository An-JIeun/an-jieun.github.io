<script setup>
import { computed, ref, toRaw } from 'vue'
import { withBase } from 'vitepress'
import { useAdmin } from '../composables/useAdmin'
import { groupProjectsByYear, projectPath, projectSlug, projectYear, stripHtml } from '../projects.js'
import EditableText from './EditableText.vue'
import AdminBar from './AdminBar.vue'
import ImageCarousel from './ImageCarousel.vue'

// 관리자 편집 스토어 — content 가 화면에 렌더되는 실제(편집 가능) 데이터
const { content, isAdmin, markDirty, revision } = useAdmin()
const data = content // 아래 템플릿에서 기존처럼 data.* 로 읽기 위한 별칭

// ── 항목 추가/삭제 헬퍼 ──
function addTo(arr, item) {
  if (!Array.isArray(arr)) return
  arr.push(JSON.parse(JSON.stringify(item)))
  markDirty()
}
function removeFrom(arr, idx) {
  if (!Array.isArray(arr)) return
  if (typeof window !== 'undefined' && !window.confirm('이 항목을 삭제할까요?')) return
  arr.splice(idx, 1)
  markDirty()
}
// 새 항목 템플릿
const T = {
  link: { label: '링크', url: 'https://', icon: 'blog' },
  skillGroup: { category: '새 분류', items: ['새 항목'] },
  experience: { role: '역할', org: '소속', period: '', description: '' },
  award: { title: '수상명', org: '', date: '', description: '' },
  cert: { name: '자격명', org: '', date: '', id: '' },
  education: { org: '학교', degree: '', period: '' },
  paper: { title: '논문 제목', authors: '', venue: '', year: '', doi: '', description: '', links: [] },
  project: { name: '새 프로젝트', slug: '', category: '개인 프로젝트', period: '', role: '', description: '', detail: '', tech: [], keywordSnippet: [], links: [], images: [], videos: [] },
  projLink: { label: '링크', url: 'https://' },
}

// 프로젝트를 연도별(최신순)로 그룹핑 (순서 규칙은 상세 페이지의 이전/다음과 공유)
// 관리자 편집 중에는 '기간'을 한 글자씩 고칠 때마다 항목이 다른 연도로 튀어
// 입력 포커스를 잃지 않도록, 필드에서 포커스가 빠질 때(layoutTick)만 재정렬한다.
const layoutTick = ref(0)
function relayoutProjects() {
  if (isAdmin.value) layoutTick.value++
}
const groupedProjects = computed(() => {
  layoutTick.value
  revision.value
  const list = data.projects || []
  if (!isAdmin.value) return groupProjectsByYear(list)
  void list.length // 추가·삭제는 즉시 반영
  return groupProjectsByYear(toRaw(list)).map((g) => ({
    ...g,
    items: g.items.map((it) => ({ project: list[it.idx], idx: it.idx })),
  }))
})

// 연도 헤더와 같은 값이면 기간은 생략, "2025 (기말과제)" 처럼 덧붙인 정보가 있을 때만 표시
function projectPeriodNote(project) {
  const period = String(project.period || '').trim()
  return period && period !== String(projectYear(project)) ? period : ''
}

// "연구실 내부 프로젝트" → "연구실 내부" (행 안의 작은 라벨용)
function projectCategoryLabel(project) {
  return String(project.category || '').replace(/\s*프로젝트$/, '').trim()
}

// 프로젝트 상세 페이지 주소 (/projects/<slug>.html)
const projectHref = (project, idx) => withBase(projectPath(project, idx))

function printPage() {
  if (typeof window !== 'undefined') window.print()
}

const icons = {
  github: 'M12 .5A11.5 11.5 0 0 0 .5 12a11.5 11.5 0 0 0 7.86 10.92c.58.1.79-.25.79-.56v-2c-3.2.7-3.88-1.37-3.88-1.37-.53-1.34-1.3-1.7-1.3-1.7-1.06-.72.08-.71.08-.71 1.17.08 1.79 1.2 1.79 1.2 1.04 1.79 2.73 1.27 3.4.97.1-.75.4-1.27.73-1.56-2.55-.29-5.24-1.28-5.24-5.7 0-1.26.45-2.29 1.19-3.1-.12-.29-.52-1.46.11-3.05 0 0 .97-.31 3.18 1.18a11 11 0 0 1 5.8 0c2.2-1.49 3.17-1.18 3.17-1.18.63 1.59.23 2.76.11 3.05.74.81 1.19 1.84 1.19 3.1 0 4.43-2.7 5.4-5.26 5.69.41.36.78 1.06.78 2.14v3.17c0 .31.21.67.8.56A11.5 11.5 0 0 0 23.5 12 11.5 11.5 0 0 0 12 .5Z',
  linkedin: 'M20.45 20.45h-3.56v-5.57c0-1.33-.03-3.04-1.85-3.04-1.86 0-2.14 1.45-2.14 2.94v5.67H9.35V9h3.41v1.56h.05c.47-.9 1.63-1.85 3.37-1.85 3.6 0 4.27 2.37 4.27 5.46v6.28zM5.34 7.43a2.06 2.06 0 1 1 0-4.13 2.06 2.06 0 0 1 0 4.13zM7.12 20.45H3.56V9h3.56zM22.22 0H1.77C.79 0 0 .78 0 1.73v20.54C0 23.22.79 24 1.77 24h20.45c.98 0 1.78-.78 1.78-1.73V1.73C24 .78 23.2 0 22.22 0z',
  mail: 'M2 4h20v16H2V4Zm2 2v.4l8 5 8-5V6H4Zm16 2.6-8 5-8-5V18h16V8.6Z',
  blog: 'M4 3h16v18l-8-4-8 4V3Zm2 2v11.8l6-3 6 3V5H6Z',
  velog: 'M4 4h3.7l4.3 11.4L16.3 4H20l-6.1 16h-3.7z'
}

const PROJECT_SUMMARY_LIMIT = 88

function getProjectSummary(project) {
  const sourceText = stripHtml(project.summary || project.description).split('· 성과:')[0].trim()
  if (!sourceText) return ''
  if (sourceText.length <= PROJECT_SUMMARY_LIMIT) return sourceText
  return `${sourceText.slice(0, PROJECT_SUMMARY_LIMIT - 1).trimEnd()}…`
}

function getProjectSnippets(project) {
  return Array.isArray(project.keywordSnippet) ? project.keywordSnippet : []
}
</script>

<template>
  <div class="portfolio">
    <!-- 관리자 로그인 / 편집 컨트롤 (플로팅) -->
    <AdminBar />

    <!-- ── 헤더 ── -->
    <header class="pf-header">
      <img v-if="data.avatar" class="pf-avatar" :src="data.avatar" :alt="data.name" />
      <div class="pf-headtext">
        <h1 class="pf-name"><EditableText :obj="data" field="name" inline placeholder="이름" /></h1>
        <p class="pf-title"><EditableText :obj="data" field="title" inline placeholder="직함 / 분야" /></p>
        <p class="pf-tagline"><EditableText :obj="data" field="tagline" inline placeholder="한 줄 소개" /></p>
        <div class="pf-meta">
          <span v-if="data.location || isAdmin">📍 <EditableText :obj="data" field="location" inline placeholder="지역" /></span>
          <span v-if="data.email || isAdmin">✉️
            <a v-if="!isAdmin" :href="'mailto:' + data.email">{{ data.email }}</a>
            <EditableText v-else :obj="data" field="email" inline placeholder="이메일" />
          </span>
        </div>
        <div class="pf-links">
          <span v-for="(l, li) in data.links" :key="li" class="pf-linkwrap">
            <a class="pf-link" :href="l.url"
               :target="l.url.startsWith('http') ? '_blank' : undefined" rel="noopener"
               @click="isAdmin ? $event.preventDefault() : null">
              <svg v-if="icons[l.icon]" viewBox="0 0 24 24" width="16" height="16" aria-hidden="true">
                <path :d="icons[l.icon]" fill="currentColor" />
              </svg>
              <span v-if="!isAdmin">{{ l.label }}</span>
              <EditableText v-else :obj="l" field="label" inline placeholder="이름" />
            </a>
            <template v-if="isAdmin">
              <span class="pf-linkedit">
                <EditableText :obj="l" field="url" inline placeholder="URL" />
                <EditableText :obj="l" field="icon" inline placeholder="아이콘(github/linkedin/blog/mail)" />
              </span>
              <button class="pf-del pf-del-x no-print" type="button" title="링크 삭제" @click="removeFrom(data.links, li)">×</button>
            </template>
          </span>
          <button v-if="isAdmin" class="pf-add pf-add-tag no-print" type="button" @click="addTo(data.links, T.link)">＋ 링크</button>
        </div>
        <div v-if="isAdmin" class="pf-actions no-print">
          <a v-if="data.resumePdf" class="pf-btn pf-btn-brand" :href="data.resumePdf" target="_blank" rel="noopener">⬇ PDF 다운로드</a>
          <button class="pf-btn" type="button" @click="printPage">🖨 인쇄 / PDF로 저장</button>
        </div>
      </div>
    </header>

    <!-- ── About ── -->
    <section v-if="data.about || isAdmin" class="pf-section">
      <h2 class="pf-h2">About</h2>
      <div class="pf-about">
        <EditableText :obj="data" field="about" rich placeholder="자기소개를 입력하세요" />
      </div>
    </section>

    <!-- ── Skills · Education · Certifications · Experience · Awards (간결한 목록) ── -->
    <div class="pf-briefs">
      <!-- Skills -->
      <section v-if="(data.skills && data.skills.length) || isAdmin" class="pf-brief">
        <h2 class="pf-brief-h">Skills</h2>
        <div class="pf-brief-body">
          <div class="pf-brief-list">
            <div v-for="(s, si) in data.skills" :key="si" class="pf-skillrow">
              <h3 class="pf-skillcat">
                <EditableText :obj="s" field="category" inline placeholder="분류" />
                <button v-if="isAdmin" class="pf-del pf-del-x no-print" type="button" title="분류 삭제" @click="removeFrom(data.skills, si)">×</button>
              </h3>
              <div class="pf-skillitems">
                <span v-for="(it, ii) in s.items" :key="ii" class="pf-skillitem">
                  <EditableText :obj="s.items" :field="ii" inline placeholder="항목" />
                  <button v-if="isAdmin" class="pf-del pf-del-x no-print" type="button" title="삭제" @click="removeFrom(s.items, ii)">×</button>
                </span>
                <button v-if="isAdmin" class="pf-add pf-add-tag no-print" type="button" @click="addTo(s.items, '새 항목')">＋</button>
              </div>
            </div>
          </div>
          <button v-if="isAdmin" class="pf-add no-print" type="button" @click="addTo(data.skills, T.skillGroup)">＋ 분류 추가</button>
        </div>
      </section>

      <!-- Education -->
      <section v-if="(data.education && data.education.length) || isAdmin" class="pf-brief">
        <h2 class="pf-brief-h">Education</h2>
        <div class="pf-brief-body">
          <div class="pf-brief-list">
            <div v-for="(ed, i) in data.education" :key="i" class="pf-brief-item">
              <div class="pf-brief-head">
                <strong><EditableText :obj="ed" field="org" inline placeholder="학교" /></strong>
                <span class="pf-period"><EditableText :obj="ed" field="period" inline placeholder="기간" /></span>
                <button v-if="isAdmin" class="pf-del no-print" type="button" @click="removeFrom(data.education, i)">삭제</button>
              </div>
              <div v-if="ed.degree || isAdmin" class="pf-brief-note">
                <EditableText :obj="ed" field="degree" inline placeholder="학위 / 전공" />
              </div>
            </div>
          </div>
          <button v-if="isAdmin" class="pf-add no-print" type="button" @click="addTo(data.education, T.education)">＋ 학력 추가</button>
        </div>
      </section>

      <!-- Certifications -->
      <section v-if="(data.certifications && data.certifications.length) || isAdmin" class="pf-brief">
        <h2 class="pf-brief-h">Certifications</h2>
        <div class="pf-brief-body">
          <div class="pf-brief-list">
            <div v-for="(c, i) in data.certifications" :key="i" class="pf-brief-item">
              <div class="pf-brief-head">
                <strong><EditableText :obj="c" field="name" inline placeholder="자격명" /></strong>
                <template v-if="c.org || isAdmin"> · <EditableText :obj="c" field="org" inline placeholder="기관" /></template>
                <span class="pf-period"><EditableText :obj="c" field="date" inline placeholder="취득일" /></span>
                <button v-if="isAdmin" class="pf-del no-print" type="button" @click="removeFrom(data.certifications, i)">삭제</button>
              </div>
              <div v-if="c.id || isAdmin" class="pf-brief-note">자격번호: <EditableText :obj="c" field="id" inline placeholder="번호" /></div>
            </div>
          </div>
          <button v-if="isAdmin" class="pf-add no-print" type="button" @click="addTo(data.certifications, T.cert)">＋ 자격증 추가</button>
        </div>
      </section>

      <!-- Experience -->
      <section v-if="(data.experience && data.experience.length) || isAdmin" class="pf-brief">
        <h2 class="pf-brief-h">Experience</h2>
        <div class="pf-brief-body">
          <div class="pf-brief-list">
            <div v-for="(e, i) in data.experience" :key="i" class="pf-brief-item">
              <div class="pf-brief-head">
                <strong><EditableText :obj="e" field="role" inline placeholder="역할" /></strong> ·
                <EditableText :obj="e" field="org" inline placeholder="소속" />
                <span class="pf-period"><EditableText :obj="e" field="period" inline placeholder="기간" /></span>
                <button v-if="isAdmin" class="pf-del no-print" type="button" @click="removeFrom(data.experience, i)">삭제</button>
              </div>
              <div v-if="e.description || isAdmin" class="pf-brief-note">
                <EditableText :obj="e" field="description" rich placeholder="설명" />
              </div>
            </div>
          </div>
          <button v-if="isAdmin" class="pf-add no-print" type="button" @click="addTo(data.experience, T.experience)">＋ 경력 추가</button>
        </div>
      </section>

      <!-- Awards -->
      <section v-if="(data.awards && data.awards.length) || isAdmin" class="pf-brief">
        <h2 class="pf-brief-h">Awards</h2>
        <div class="pf-brief-body">
          <div class="pf-brief-list">
            <div v-for="(a, i) in data.awards" :key="i" class="pf-brief-item">
              <div class="pf-brief-head">
                <strong><EditableText :obj="a" field="title" inline placeholder="수상명" /></strong>
                <template v-if="a.org || isAdmin"> · <EditableText :obj="a" field="org" inline placeholder="기관" /></template>
                <span class="pf-period"><EditableText :obj="a" field="date" inline placeholder="연도" /></span>
                <button v-if="isAdmin" class="pf-del no-print" type="button" @click="removeFrom(data.awards, i)">삭제</button>
              </div>
              <div v-if="a.description || isAdmin" class="pf-brief-note">
                <EditableText :obj="a" field="description" rich placeholder="설명" />
              </div>
            </div>
          </div>
          <button v-if="isAdmin" class="pf-add no-print" type="button" @click="addTo(data.awards, T.award)">＋ 수상 추가</button>
        </div>
      </section>
    </div>

    <!-- ── Paper ── -->
    <section v-if="(data.papers && data.papers.length) || isAdmin" class="pf-section">
      <h2 class="pf-h2">Paper</h2>
      <div class="pf-timeline">
        <div v-for="(p, i) in data.papers" :key="i" class="pf-tl-item">
          <div class="pf-tl-head">
            <strong><EditableText :obj="p" field="title" inline placeholder="논문 제목" /></strong>
            <span class="pf-period"><EditableText :obj="p" field="year" inline placeholder="연도" /></span>
            <button v-if="isAdmin" class="pf-del no-print" type="button" @click="removeFrom(data.papers, i)">삭제</button>
          </div>
          <div v-if="p.authors || p.venue || p.doi || isAdmin" class="pf-papermeta">
            <span v-if="p.authors || isAdmin"><EditableText :obj="p" field="authors" inline placeholder="저자 / 역할" /></span>
            <template v-if="p.venue || isAdmin"> · <EditableText :obj="p" field="venue" inline placeholder="게재지 · 권호" /></template>
            <template v-if="p.doi || isAdmin"> · DOI <EditableText :obj="p" field="doi" inline placeholder="DOI" /></template>
          </div>
          <div v-if="p.description || isAdmin" class="pf-desc">
            <EditableText :obj="p" field="description" rich placeholder="논문 설명" />
          </div>
        </div>
      </div>
      <button v-if="isAdmin" class="pf-add no-print" type="button" @click="addTo(data.papers, T.paper)">＋ 논문 추가</button>
    </section>

    <!-- ── Projects ── -->
    <section v-if="(data.projects && data.projects.length) || isAdmin" id="projects" class="pf-section pf-section--projects">
      <h2 class="pf-h2">Projects</h2>
      <div v-for="g in groupedProjects" :key="g.label" class="pf-yeargroup" @focusout="relayoutProjects">
        <h3 class="pf-yearhead">
          <span class="pf-year">{{ g.label }}</span>
          <span class="pf-yearcount">{{ g.items.length }} {{ g.items.length === 1 ? 'project' : 'projects' }}</span>
        </h3>
        <div class="pf-projlist">
          <div v-for="it in g.items" :key="it.idx" class="pf-projitem">
            <!-- 방문자: 클릭하면 프로젝트 상세 페이지로 이동 -->
            <a v-if="!isAdmin" class="pf-projrow" :href="projectHref(it.project, it.idx)">
              <span class="pf-projmain">
                <span class="pf-projname">{{ it.project.name }}</span>
                <span v-if="projectCategoryLabel(it.project)" class="pf-projcat">{{ projectCategoryLabel(it.project) }}</span>
                <span v-if="projectPeriodNote(it.project)" class="pf-projmeta"> · {{ projectPeriodNote(it.project) }}</span>
                <span v-if="it.project.role" class="pf-projmeta"> · {{ it.project.role }}</span>
                <span v-if="getProjectSummary(it.project)" class="pf-projsummary">{{ getProjectSummary(it.project) }}</span>
              </span>
              <span class="pf-projgo no-print" aria-hidden="true">→</span>
            </a>
            <!-- 관리자: 편집용 헤더 (필드 클릭 = 편집) -->
            <div v-else class="pf-projrow pf-projrow--edit">
              <span class="pf-projmain pf-projmain--edit">
                <EditableText :obj="it.project" field="name" inline placeholder="프로젝트명" />
                <span class="pf-projmeta"> · <EditableText :obj="it.project" field="category" inline placeholder="카테고리" /></span>
                <span class="pf-projmeta"> · <EditableText :obj="it.project" field="period" inline placeholder="기간 (예: 2026)" /></span>
                <span class="pf-projmeta"> · <EditableText :obj="it.project" field="role" inline placeholder="역할" /></span>
                <span class="pf-projslug no-print">
                  주소: /projects/<EditableText :obj="it.project" field="slug" inline :placeholder="projectSlug(it.project, it.idx)" />.html
                  <a :href="projectHref(it.project, it.idx)">상세 페이지 열기 →</a>
                </span>
              </span>
              <button class="pf-del no-print" type="button" title="프로젝트 삭제" @click="removeFrom(data.projects, it.idx)">삭제</button>
            </div>

            <!-- 상세 내용: 관리자 편집 화면과 인쇄(PDF)에서만 펼쳐 보인다 -->
            <div v-show="isAdmin" class="pf-projdetail">
              <div v-if="it.project.description || isAdmin" class="pf-desc">
                <EditableText :obj="it.project" field="description" rich placeholder="프로젝트 설명" />
              </div>

              <!-- 사진 캐러셀 -->
              <ImageCarousel :owner="it.project" />

              <!-- 키워드 스니펫 -->
              <div v-if="getProjectSnippets(it.project).length || isAdmin" class="pf-projsnippets">
                <span v-for="(snippet, si) in it.project.keywordSnippet" :key="si" class="pf-tag pf-tag-sm">
                  <EditableText :obj="it.project.keywordSnippet" :field="si" inline placeholder="키워드" />
                  <button v-if="isAdmin" class="pf-del pf-del-x no-print" type="button" title="삭제" @click="removeFrom(it.project.keywordSnippet, si)">×</button>
                </span>
                <button v-if="isAdmin" class="pf-add pf-add-tag no-print" type="button" @click="addTo(it.project.keywordSnippet, '키워드')">＋</button>
              </div>

              <!-- 기술 태그 -->
              <div v-if="(it.project.tech && it.project.tech.length) || isAdmin" class="pf-tags">
                <span v-for="(t, ti) in it.project.tech" :key="ti" class="pf-tag pf-tag-sm">
                  <EditableText :obj="it.project.tech" :field="ti" inline placeholder="기술" />
                  <button v-if="isAdmin" class="pf-del pf-del-x no-print" type="button" title="삭제" @click="removeFrom(it.project.tech, ti)">×</button>
                </span>
                <button v-if="isAdmin" class="pf-add pf-add-tag no-print" type="button" @click="addTo(it.project.tech, '기술')">＋</button>
              </div>

              <!-- 링크 -->
              <div v-if="(it.project.links && it.project.links.length) || isAdmin" class="pf-projlinks">
                <span v-for="(ln, lni) in it.project.links" :key="lni" class="pf-projlinkwrap">
                  <a v-if="!isAdmin" :href="ln.url"
                     :target="ln.url.startsWith('http') ? '_blank' : undefined" rel="noopener">{{ ln.label }} ↗</a>
                  <template v-else>
                    <EditableText :obj="ln" field="label" inline placeholder="링크 이름" />
                    <EditableText :obj="ln" field="url" inline placeholder="URL" />
                    <button class="pf-del pf-del-x no-print" type="button" title="삭제" @click="removeFrom(it.project.links, lni)">×</button>
                  </template>
                </span>
                <button v-if="isAdmin" class="pf-add pf-add-tag no-print" type="button" @click="addTo(it.project.links, T.projLink)">＋ 링크</button>
              </div>
            </div>
          </div>
        </div>
      </div>
      <button v-if="isAdmin" class="pf-add no-print" type="button" @click="addTo(data.projects, T.project)">＋ 프로젝트 추가</button>
    </section>

  </div>
</template>

<style scoped>
.portfolio {
  max-width: 880px;
  margin: 0 auto;
  padding: 40px 24px 64px;
  color: var(--vp-c-text-1);
}

/* 헤더 */
.pf-header {
  display: flex;
  gap: 28px;
  align-items: center;
  padding-bottom: 28px;
  border-bottom: 1px solid var(--vp-c-divider);
}
.pf-avatar {
  width: 132px;
  height: 132px;
  border-radius: 50%;
  object-fit: cover;
  border: 3px solid var(--vp-c-brand-1);
  flex-shrink: 0;
}
.pf-name { font-size: 2rem; font-weight: 800; line-height: 1.2; margin: 0; }
.pf-title { font-size: 1.1rem; color: var(--vp-c-brand-1); font-weight: 600; margin: 4px 0 0; }
.pf-tagline { color: var(--vp-c-text-2); margin: 8px 0 0; }
.pf-meta { display: flex; flex-wrap: wrap; gap: 16px; margin-top: 10px; font-size: .9rem; color: var(--vp-c-text-2); }
.pf-meta a { color: inherit; }
.pf-links { display: flex; flex-wrap: wrap; align-items: center; gap: 10px; margin-top: 14px; }
.pf-linkwrap { display: inline-flex; align-items: center; gap: 4px; }
.pf-linkedit { display: inline-flex; flex-direction: column; font-size: .72rem; color: var(--vp-c-text-3); }
.pf-link {
  display: inline-flex; align-items: center; gap: 6px;
  font-size: .85rem; font-weight: 500;
  padding: 5px 12px; border-radius: 20px;
  border: 1px solid var(--vp-c-divider);
  color: var(--vp-c-text-1); text-decoration: none;
  transition: border-color .2s, color .2s;
}
.pf-link:hover { border-color: var(--vp-c-brand-1); color: var(--vp-c-brand-1); }

/* 액션 버튼 */
.pf-actions { display: flex; gap: 10px; margin-top: 16px; }
.pf-btn {
  font-size: .88rem; font-weight: 600; cursor: pointer;
  padding: 8px 16px; border-radius: 8px;
  border: 1px solid var(--vp-c-divider); background: var(--vp-c-bg-soft);
  color: var(--vp-c-text-1); text-decoration: none;
}
.pf-btn:hover { border-color: var(--vp-c-brand-1); }
.pf-btn-brand { background: var(--vp-c-brand-3); border-color: var(--vp-c-brand-3); color: #fff; }
.pf-btn-brand:hover { background: var(--vp-c-brand-3); border-color: var(--vp-c-brand-3); color: #fff; opacity: .88; }

/* 섹션 */
.pf-section { margin-top: 36px; }
.pf-h2 {
  font-size: 1.35rem; font-weight: 700; margin: 0 0 16px;
  padding-bottom: 8px; border-bottom: 2px solid var(--vp-c-brand-1); display: inline-block;
}
.pf-about { line-height: 1.75; color: var(--vp-c-text-1); }

/* 스킬·학력·자격증·경력·수상 — 왼쪽 제목 + 오른쪽 한 줄 목록 */
.pf-briefs { margin-top: 32px; border-top: 1px solid var(--vp-c-divider); }
.pf-brief {
  display: grid; grid-template-columns: 116px minmax(0, 1fr); column-gap: 20px;
  padding: 10px 0; border-bottom: 1px solid var(--vp-c-divider);
}
.pf-brief-h { margin: 0; font-size: .88rem; font-weight: 700; line-height: 1.6; color: var(--vp-c-brand-1); }
.pf-brief-list { display: flex; flex-direction: column; gap: 3px; font-size: .88rem; line-height: 1.6; }
/* 내용은 한 줄로 흐르고, 기간은 항상 첫 줄 오른쪽 끝에 고정 */
.pf-brief-item { position: relative; padding-right: 88px; }
.pf-brief-head { display: inline; }
.pf-brief-note { display: inline; margin-left: 8px; font-size: .82rem; color: var(--vp-c-text-3); }
.pf-brief .pf-period { position: absolute; top: 0; right: 0; line-height: 1.76; font-variant-numeric: tabular-nums; }

/* 논문 메타(저자·게재지·DOI) */
.pf-papermeta { font-size: .84rem; color: var(--vp-c-text-3); margin-top: 4px; }

/* 스킬 */
.pf-skillrow { display: grid; grid-template-columns: 210px minmax(0, 1fr); column-gap: 12px; }
.pf-skillcat { margin: 0; font-size: inherit; font-weight: 600; line-height: inherit; color: var(--vp-c-text-1); }
.pf-skillitems { display: flex; flex-wrap: wrap; align-items: baseline; color: var(--vp-c-text-2); }
.pf-skillitem:not(:last-of-type)::after { content: '·'; margin: 0 5px; color: var(--vp-c-text-3); }

/* 태그 */
.pf-tags { display: flex; flex-wrap: wrap; align-items: center; gap: 8px; }
.pf-tag {
  display: inline-flex; align-items: center; gap: 4px;
  font-size: .82rem; padding: 4px 10px; border-radius: 6px;
  background: var(--vp-c-brand-soft); color: var(--vp-c-brand-1); font-weight: 500;
}
.pf-tag-sm { background: var(--vp-c-default-soft); color: var(--vp-c-text-2); }

.pf-period { font-size: .8rem; color: var(--vp-c-text-3); white-space: nowrap; }
.pf-desc { font-size: .92rem; line-height: 1.65; color: var(--vp-c-text-2); margin: 6px 0; }

/* 추가/삭제 버튼 */
.pf-add {
  margin-top: 12px;
  font-size: .8rem; font-weight: 600; cursor: pointer;
  padding: 5px 12px; border-radius: 8px;
  border: 1px dashed var(--vp-c-brand-1); background: transparent;
  color: var(--vp-c-brand-1);
}
.pf-add:hover { background: var(--vp-c-brand-soft); }
.pf-add-tag { margin-top: 0; padding: 3px 9px; border-radius: 6px; }
.pf-del {
  font-size: .72rem; font-weight: 600; cursor: pointer;
  padding: 2px 8px; border-radius: 6px; margin-left: 6px;
  border: 1px solid var(--vp-c-divider); background: transparent;
  color: var(--vp-c-text-3);
}
.pf-del:hover { border-color: #e11d48; color: #e11d48; }
.pf-del-x {
  margin-left: 2px; padding: 0; width: 16px; height: 16px; line-height: 1;
  border-radius: 50%; font-size: .78rem;
}

/* 프로젝트 — 연도 그룹(최신순): 왼쪽 연도 기둥 + 오른쪽 목록 */
.pf-yeargroup {
  display: grid;
  grid-template-columns: 92px minmax(0, 1fr);
  column-gap: 20px;
  padding: 22px 0 6px;
  border-top: 2px solid var(--vp-c-divider);
}
.pf-yeargroup:first-of-type { border-top: none; padding-top: 4px; }
.pf-yearhead {
  align-self: start;
  position: sticky;
  top: calc(var(--vp-nav-height, 64px) + 16px);
  display: flex; flex-direction: column; gap: 6px;
  margin: 0; padding-top: 10px;
}
.pf-year {
  font-size: 1.7rem; font-weight: 800; line-height: 1;
  letter-spacing: -.02em; font-variant-numeric: tabular-nums;
  color: var(--vp-c-brand-1);
}
.pf-yearcount { font-size: .74rem; font-weight: 500; color: var(--vp-c-text-3); }
.pf-projlist {
  display: flex; flex-direction: column;
  border-left: 2px solid var(--vp-c-brand-soft);
  padding-left: 12px;
}
.pf-projitem + .pf-projitem { border-top: 1px solid var(--vp-c-divider); }
.pf-projcat {
  display: inline-block; vertical-align: 2px;
  margin-left: 8px; padding: 1px 7px; border-radius: 5px;
  font-size: .7rem; font-weight: 600;
  background: var(--vp-c-default-soft); color: var(--vp-c-text-2);
}
.pf-projrow {
  display: flex; align-items: center; gap: 12px; width: 100%;
  padding: 12px 8px; margin: 0;
  background: none; border: none; border-radius: 8px; cursor: pointer;
  text-align: left; color: inherit; font: inherit; text-decoration: none;
  transition: background .15s ease;
}
.pf-projrow--edit { cursor: default; align-items: flex-start; }
.pf-projrow:hover:not(.pf-projrow--edit) { background: var(--vp-c-bg-soft); }
.pf-projgo {
  flex-shrink: 0; font-size: .95rem; color: var(--vp-c-text-3);
  transition: transform .18s ease, color .18s ease;
}
.pf-projrow:hover .pf-projgo { transform: translateX(3px); color: var(--vp-c-brand-1); }
.pf-projslug { display: block; margin-top: 4px; font-size: .74rem; color: var(--vp-c-text-3); }
.pf-projslug a { margin-left: 8px; font-weight: 600; color: var(--vp-c-brand-1); }
.pf-projmain { min-width: 0; flex: 1; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.pf-projmain--edit { white-space: normal; overflow: visible; }
.pf-projname { font-weight: 700; font-size: .96rem; color: var(--vp-c-text-1); }
.pf-projmeta { font-size: .84rem; color: var(--vp-c-text-3); }
.pf-projsummary {
  display: block;
  margin-top: 4px;
  font-size: .84rem;
  color: var(--vp-c-text-2);
  white-space: normal;
  overflow: hidden;
  text-overflow: ellipsis;
}
.pf-projdetail { padding: 2px 2px 16px 24px; }
.pf-projsnippets { display: flex; flex-wrap: wrap; align-items: center; gap: 8px; margin: 10px 0 6px; }
.pf-projlinks { display: flex; flex-wrap: wrap; align-items: center; gap: 14px; margin-top: 10px; }
.pf-projlinkwrap { display: inline-flex; align-items: center; gap: 6px; }
.pf-projlinks a { font-size: .85rem; font-weight: 600; color: var(--vp-c-brand-1); text-decoration: none; }

/* 타임라인 */
.pf-timeline { display: flex; flex-direction: column; gap: 16px; }
.pf-tl-head { display: flex; flex-wrap: wrap; align-items: baseline; gap: 10px; }

@media (max-width: 640px) {
  .pf-header { flex-direction: column; text-align: center; }
  .pf-meta, .pf-links, .pf-actions { justify-content: center; }
  .pf-brief { grid-template-columns: minmax(0, 1fr); row-gap: 2px; }
  .pf-skillrow { grid-template-columns: minmax(0, 1fr); }
  /* 좁은 화면: 연도를 목록 위 한 줄 헤더로 */
  .pf-yeargroup { grid-template-columns: minmax(0, 1fr); padding-top: 18px; }
  .pf-yearhead { position: static; flex-direction: row; align-items: baseline; gap: 10px; padding: 0 0 8px; }
  .pf-year { font-size: 1.4rem; }
  .pf-projlist { padding-left: 10px; }
}

/* ── 인쇄 / PDF ── */
@media print {
  /* 화면과 동일하게 색·배경(칩·카드 포함)을 그대로 인쇄 */
  .portfolio,
  .portfolio * {
    -webkit-print-color-adjust: exact !important;
    print-color-adjust: exact !important;
  }
  .no-print { display: none !important; }
  .portfolio { max-width: 100%; padding: 0; }
  .pf-section { break-inside: avoid; }
  .pf-brief { break-inside: avoid; }
  .pf-section--projects { break-before: page; page-break-before: always; }
  .pf-projitem { break-inside: avoid; }
  /* 인쇄: 연도를 목록 위 헤더로 (본문 폭 확보), 헤더가 페이지 끝에 홀로 남지 않게 */
  .pf-yeargroup { grid-template-columns: minmax(0, 1fr); }
  .pf-yearhead { position: static; flex-direction: row; align-items: baseline; gap: 10px; padding: 0 0 6px; break-after: avoid; page-break-after: avoid; }
  .pf-projmain { white-space: normal; overflow: visible; } /* 프로젝트명·역할 전체 표시 */
  .pf-projrow { padding: 10px 2px; }
  .pf-projsummary { display: none !important; } /* 미리보기(요약) 텍스트 숨김 */
  .pf-projdetail { display: block !important; } /* 전체 설명만 펼쳐서 표시 */
  a { text-decoration: none; }
}
</style>
