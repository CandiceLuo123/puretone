<script setup lang="ts">
import { computed, ref, watch } from 'vue';
import { Icon } from '@iconify/vue';
import iconSparkles from '@iconify/icons-tabler/sparkles';
import iconRefresh from '@iconify/icons-tabler/refresh';
import iconPin from '@iconify/icons-tabler/pin';
import iconPlayerPlay from '@iconify/icons-tabler/player-play';
import iconPuzzle from '@iconify/icons-tabler/puzzle';
import iconX from '@iconify/icons-tabler/x';
import type { PinnedSource, UnblockCandidate } from '@/types/music';
import { useUiStore } from '@/stores/ui';
import { usePlayerStore } from '@/stores/player';
import { useSettingsStore } from '@/stores/settings';
import { usePluginsStore } from '@/stores/plugins';
import { useI18n } from '@/i18n';
import { useDraggableSheet } from '@/composables/useDraggableSheet';
import { echoSystem } from '@/native/echoSystem';
import { pluginRuntime } from '@/services/plugins/pluginRuntime';
import { kugouApi } from '@/services/kugou/kugouEngine';

const ui = useUiStore();
const player = usePlayerStore();
const settings = useSettingsStore();
const plugins = usePluginsStore();
const { t } = useI18n();

const dragSheet = useDraggableSheet({
  onDismiss: () => {
    ui.unblockModalSong = null;
  },
});

interface ResolverDiagItem {
  pluginId: string;
  pluginName: string;
  count: number;
  status: 'matched' | 'empty' | 'error';
  hint?: string;
}

const scanning = ref(false);
const applyingId = ref('');
const candidates = ref<UnblockCandidate[]>([]);
const diagnostics = ref<ResolverDiagItem[]>([]);
const pinned = ref<PinnedSource | null>(null);

const hasAudioPlugin = computed(() => plugins.hasAudioResolverPlugin);

function normalizeCmp(str: string): string {
  return String(str || '')
    .toLowerCase()
    .replace(/[\s\-_·•()（）\[\]【】'"`.,!?，。！？]/g, '');
}

async function scanKugouAltCandidates(song: NonNullable<typeof ui.unblockModalSong>): Promise<UnblockCandidate[]> {
  const title = String(song.title || '').trim();
  if (!title) return [];
  const artist = String(song.artist || '').trim();
  const keyword = artist ? `${title} ${artist}` : title;
  const curHash = String(song.hash || '').toLowerCase();
  try {
    const res = await kugouApi.searchSongs(keyword, 1, 14);
    const list = Array.isArray(res?.songs) ? res.songs : [];
    const targetTitle = normalizeCmp(title);
    const targetArtist = normalizeCmp(artist);
    const seen = new Set<string>(curHash ? [curHash] : []);
    const out: UnblockCandidate[] = [];
    for (const item of list) {
      const h = String(item.hash || '').toLowerCase();
      if (!h || seen.has(h)) continue;
      seen.add(h);
      const itemTitle = normalizeCmp(item.title || '');
      const itemArtist = normalizeCmp(item.artist || '');
      const titleMatch = itemTitle === targetTitle ? 0.48 : itemTitle.includes(targetTitle) || targetTitle.includes(itemTitle) ? 0.34 : 0.14;
      const artistMatch =
        targetArtist && (itemArtist === targetArtist || itemArtist.includes(targetArtist) || targetArtist.includes(itemArtist))
          ? 0.34
          : 0.08;
      const isAccompany = /伴奏|纯音乐|卡拉ok|karaoke|instrumental|消音/i.test(item.title || '') && !/伴奏|纯音乐|instrumental/i.test(title);
      const score = Math.max(0.12, Math.min(0.95, titleMatch + artistMatch - (isAccompany ? 0.32 : 0)));
      if (score < 0.32) continue;
      out.push({
        id: `kugou-alt:${h}`,
        channel: 'kugou-alt',
        channelLabel: isAccompany ? '同曲伴奏' : '同曲异版',
        sourcePlatform: 'kg',
        hash: item.hash,
        externalId: String(item.albumId || ''),
        title: item.title,
        artist: item.artist,
        album: item.album || '',
        duration: item.duration || 0,
        quality: settings.quality,
        score,
      });
    }
    return out.sort((a, b) => b.score - a.score).slice(0, 6);
  } catch {
    return [];
  }
}

async function runScan() {
  const song = ui.unblockModalSong;
  if (!song) return;
  candidates.value = [];
  diagnostics.value = [];
  pinned.value = null;

  scanning.value = true;
  try {
    const [pinRes, pluginRes, kgAlts] = await Promise.all([
      hasAudioPlugin.value ? pluginRuntime.getPinnedAudio(song).catch(() => null) : Promise.resolve(null),
      hasAudioPlugin.value
        ? pluginRuntime.scanAudioCandidatesWithDiagnostics(song, settings.quality).catch(() => ({
            candidates: [] as UnblockCandidate[],
            diagnostics: [] as ResolverDiagItem[],
          }))
        : Promise.resolve({ candidates: [] as UnblockCandidate[], diagnostics: [] as ResolverDiagItem[] }),
      scanKugouAltCandidates(song),
    ]);
    pinned.value = pinRes;
    diagnostics.value = pluginRes.diagnostics;
    const merged: UnblockCandidate[] = [...pluginRes.candidates, ...kgAlts];
    candidates.value = merged.slice(0, 20);
  } finally {
    scanning.value = false;
  }
}

function openPluginConfig(pluginId: string) {
  echoSystem.haptic('light');
  ui.unblockModalSong = null;
  plugins.openPlugin(pluginId);
}

watch(
  () => [ui.unblockModalSong, hasAudioPlugin.value],
  ([s]) => {
    if (s) void runScan();
  },
  { immediate: true },
);

async function pick(cand: UnblockCandidate, pin: boolean) {
  const song = ui.unblockModalSong;
  if (!song || applyingId.value) return;
  echoSystem.haptic('light');
  applyingId.value = cand.id;
  try {
    const ok = await player.applyUnblockCandidate(song, cand, pin);
    if (ok) ui.unblockModalSong = null;
  } finally {
    applyingId.value = '';
  }
}

async function clearPin() {
  const song = ui.unblockModalSong;
  if (!song) return;
  echoSystem.haptic('selection');
  await pluginRuntime.unpinAudioSource(song);
  pinned.value = null;
  ui.showToast('已解除锁定音源');
}

function openPluginHub() {
  echoSystem.haptic('light');
  ui.unblockModalSong = null;
  ui.openAccountSheet('plugins');
}

function platformBadge(cand: UnblockCandidate): string {
  if (cand.channelLabel) return cand.channelLabel;
  if (cand.channel === 'kugou-alt') return '同曲异版';
  return (cand.sourcePlatform || 'EXT').toUpperCase();
}
</script>

<template>
  <Transition name="lg-modal" appear>
    <div
      v-if="ui.unblockModalSong"
      class="fixed inset-0 z-[85] flex flex-col justify-end lg-scrim"
      @click="ui.unblockModalSong = null"
    >
      <div class="lg-sheet-slide" @click.stop>
        <div
          :ref="dragSheet.setSheetEl"
          class="lg-sheet-panel rounded-t-[28px] h-[78vh] max-h-[78vh] flex flex-col pb-[calc(var(--safe-bottom)+14px)]"
          :style="dragSheet.sheetStyle.value"
        >
          <div
            class="touch-none pt-3 pb-2"
            @touchstart="dragSheet.onHandleTouchStart"
            @touchmove="dragSheet.onHandleTouchMove"
            @touchend="dragSheet.onHandleTouchEnd"
            @touchcancel="dragSheet.onHandleTouchEnd"
          >
            <div class="w-11 h-1.5 rounded-full bg-[var(--text-tertiary)]/55 mx-auto" />
          </div>

          <div class="flex items-center justify-between px-5 pb-3 am-hairline-b">
            <div class="min-w-0 pr-3">
              <div class="flex items-center gap-1.5 text-[18px] font-bold text-[var(--text-primary)]">
                <Icon :icon="iconSparkles" class="w-5 h-5 am-accent-text" />
                <span>{{ t('sources.sheetTitle') }}</span>
              </div>
              <p class="text-[13px] text-[var(--text-secondary)] truncate mt-0.5">
                {{ ui.unblockModalSong.title }} · {{ ui.unblockModalSong.artist }}
              </p>
            </div>
            <div class="flex items-center gap-1.5 shrink-0">
              <button
                type="button"
                class="w-9 h-9 rounded-full bg-[var(--bg-subtle)] border-0 flex items-center justify-center text-[var(--text-primary)] am-tap"
                :disabled="scanning"
                @click="runScan"
              >
                <Icon :icon="iconRefresh" class="w-4 h-4" :class="{ 'animate-spin': scanning }" />
              </button>
              <button
                type="button"
                class="w-9 h-9 rounded-full bg-[var(--bg-subtle)] border-0 flex items-center justify-center text-[var(--text-primary)] am-tap"
                @click="ui.unblockModalSong = null"
              >
                <Icon :icon="iconX" class="w-4 h-4" />
              </button>
            </div>
          </div>

          <div class="flex-1 am-scroll px-5 py-3 space-y-2.5">
            <!-- Plugin Resolver Diagnostics Strip (always explains why a plugin returned 0 results + 1-tap config!) -->
            <div
              v-if="hasAudioPlugin && !scanning && diagnostics.length"
              class="rounded-2xl bg-[var(--bg-card)] px-3.5 py-2.5 space-y-1.5"
              data-unblock-diagnostics
            >
              <div class="text-[11.5px] font-semibold text-[var(--text-secondary)]">
                已扫描音源扩展（{{ diagnostics.length }}）
              </div>
              <div
                v-for="diag in diagnostics"
                :key="diag.pluginId"
                class="flex items-center justify-between gap-2 text-[12px]"
              >
                <div class="min-w-0 flex-1">
                  <div class="flex items-center gap-1.5">
                    <span
                      class="w-1.5 h-1.5 rounded-full shrink-0"
                      :class="
                        diag.status === 'matched'
                          ? 'bg-[#34c759]'
                          : diag.status === 'error'
                            ? 'bg-[#ff3b30]'
                            : 'bg-[#ff9500]'
                      "
                    />
                    <span class="font-semibold text-[var(--text-primary)] truncate">{{ diag.pluginName }}</span>
                    <span class="text-[11px] text-[var(--text-tertiary)] shrink-0">
                      {{ diag.count > 0 ? `${diag.count} 条候选` : diag.status === 'error' ? '扫描异常' : '0 条' }}
                    </span>
                  </div>
                  <div v-if="diag.hint" class="text-[11px] text-[var(--text-secondary)] truncate mt-0.5 pl-3">
                    {{ diag.hint }}
                  </div>
                </div>
                <button
                  v-if="diag.status !== 'matched'"
                  type="button"
                  class="px-2.5 h-7 rounded-full bg-[var(--bg-subtle)] text-[11px] font-semibold am-accent-text border-0 shrink-0 am-tap"
                  @click="openPluginConfig(diag.pluginId)"
                >
                  去配置
                </button>
              </div>
            </div>

            <!-- Compliant hint when no audio.resolver plugin is installed (still shows compliant KuGou alt versions below!) -->
            <div
              v-if="!hasAudioPlugin"
              class="rounded-[22px] bg-[var(--bg-card)] px-4 py-4 flex items-center justify-between gap-3"
            >
              <div class="flex items-center gap-3 min-w-0">
                <div class="w-10 h-10 rounded-xl bg-[var(--bg-subtle)] flex items-center justify-center am-accent-text shrink-0">
                  <Icon :icon="iconPuzzle" class="w-5 h-5" />
                </div>
                <div class="min-w-0">
                  <div class="text-[13.5px] font-bold text-[var(--text-primary)] truncate">
                    {{ t('sources.noPluginTitle') }}
                  </div>
                  <p class="text-[11.5px] leading-snug text-[var(--text-secondary)] m-0 mt-0.5 line-clamp-2">
                    {{ t('sources.noPluginDesc') }}
                  </p>
                </div>
              </div>
              <button
                type="button"
                class="h-8.5 px-3.5 rounded-full am-accent-bg text-[var(--accent-fg)] text-[12px] font-semibold border-0 shrink-0 am-tap"
                @click="openPluginHub"
              >
                {{ t('sources.goPluginHub') }}
              </button>
            </div>

            <div
              v-if="pinned"
              class="rounded-2xl bg-[var(--bg-card)] px-4 py-3 flex items-center justify-between gap-2"
            >
              <div class="min-w-0">
                <div class="text-[12px] font-semibold am-accent-text">{{ t('sources.pinnedLabel') }}</div>
                <div class="text-[14px] text-[var(--text-primary)] truncate mt-0.5">
                  {{ pinned.title }} · {{ pinned.channel === 'kugou-alt' ? '同曲异版' : pinned.sourcePlatform?.toUpperCase() }}
                </div>
              </div>
              <button
                type="button"
                class="px-3 py-1.5 rounded-full bg-[var(--bg-subtle)] text-[12px] font-medium text-[var(--text-primary)] border-0 am-tap shrink-0"
                @click="clearPin"
              >
                {{ t('sources.unpin') }}
              </button>
            </div>

            <div v-if="scanning" class="py-12 text-center text-[14px] text-[var(--text-secondary)]">
              {{ t('sources.scanning') }}
            </div>

            <div v-else-if="!candidates.length" class="py-10 text-center text-[14px] text-[var(--text-secondary)]">
              {{ t('sources.empty') }}
            </div>

            <div
              v-for="cand in candidates"
              :key="cand.id"
              class="rounded-2xl bg-[var(--bg-card)] px-4 py-3 flex items-center justify-between gap-3"
              data-unblock-candidate-row
            >
              <div class="min-w-0 flex-1">
                <div class="flex items-center gap-1.5">
                  <span class="px-1.5 py-0.5 rounded-md text-[10px] font-bold bg-[var(--bg-subtle)] am-accent-text shrink-0">
                    {{ platformBadge(cand) }}
                  </span>
                  <span class="text-[15px] font-semibold truncate text-[var(--text-primary)]">{{ cand.title }}</span>
                </div>
                <div class="text-[12px] text-[var(--text-secondary)] truncate mt-1">
                  {{ cand.artist }}<template v-if="cand.album"> · {{ cand.album }}</template> · {{ Math.round(cand.score * 100) }}%
                </div>
              </div>

              <div class="flex items-center gap-1.5 shrink-0">
                <button
                  type="button"
                  class="h-9 px-3 rounded-full bg-[var(--bg-subtle)] text-[var(--text-primary)] text-[12px] font-semibold border-0 flex items-center gap-1 am-tap"
                  :disabled="Boolean(applyingId)"
                  @click="pick(cand, false)"
                >
                  <Icon :icon="iconPlayerPlay" class="w-3.5 h-3.5" />
                  <span>{{ t('sources.preview') }}</span>
                </button>
                <button
                  type="button"
                  class="h-9 px-3 rounded-full am-accent-bg text-[var(--accent-fg)] text-[12px] font-semibold border-0 flex items-center gap-1 am-tap"
                  :disabled="Boolean(applyingId)"
                  @click="pick(cand, true)"
                >
                  <Icon :icon="iconPin" class="w-3.5 h-3.5" />
                  <span>{{ t('sources.pin') }}</span>
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </Transition>
</template>
