<script lang="ts">
  import { Icon, LoadingSpinner } from '@immich/ui';
  import { mdiAlertCircleOutline, mdiPauseCircleOutline, mdiPlayCircleOutline } from '@mdi/js';
  import { Duration } from 'luxon';
  import Hls from 'hls.js';

  interface Props {
    url: string;
    assetId?: string;
    durationInSeconds?: number;
    enablePlayback?: boolean;
    playbackOnIconHover?: boolean;
    showTime?: boolean;
    curve?: boolean;
    playIcon?: string;
    pauseIcon?: string;
  }

  let {
    url,
    assetId,
    durationInSeconds = 0,
    enablePlayback = $bindable(false),
    playbackOnIconHover = false,
    showTime = true,
    curve = false,
    playIcon = mdiPlayCircleOutline,
    pauseIcon = mdiPauseCircleOutline,
  }: Props = $props();

  let remainingSeconds = $state(durationInSeconds);
  let loading = $state(true);
  let error = $state(false);
  let player: HTMLVideoElement | undefined = $state();
  let hls: Hls | undefined;



  const loadVideo = () => {
    if (!player) return;
    
    // Fallback if no assetId provided
    if (!assetId) {
        player.src = url;
        return;
    }

    const hlsUrl = `/api/assets/${assetId}/video/hls/master.m3u8`;

    if (Hls.isSupported()) {
      if (hls) {
        hls.destroy();
      }
      
      hls = new Hls({
        autoStartLoad: false, // Wait for manifest to pick quality
      });

      hls.loadSource(hlsUrl);
      hls.attachMedia(player);

      hls.on(Hls.Events.MANIFEST_PARSED, (_event, data) => {
        // Find the level with the lowest bitrate/height to save bandwidth
        let lowestLevelIndex = 0;
        let minBitrate = Infinity;

        data.levels.forEach((level, index) => {
          if (level.bitrate < minBitrate) {
            minBitrate = level.bitrate;
            lowestLevelIndex = index;
          }
        });

        // Force this level
        if (hls) {
          hls.startLevel = lowestLevelIndex;
          hls.nextLevel = lowestLevelIndex;
          hls.startLoad();
          // player?.play(); // autoplay is on the tag
        }
      });
      
      hls.on(Hls.Events.ERROR, (event, data) => {
        if (data.fatal) {
           // Fallback to MP4 on error
           hls?.destroy();
           hls = undefined;
           player!.src = url;
        }
      });
    } else if (player.canPlayType('application/vnd.apple.mpegurl')) {
      // Native HLS
      player.src = hlsUrl;
      player.onerror = () => {
         player!.src = url;
      };
    } else {
      player.src = url;
    }
  };

  $effect(() => {
    if (!enablePlayback) {
      // Reset remaining time when playback is disabled.
      remainingSeconds = durationInSeconds;

      if (hls) {
        hls.destroy();
        hls = undefined;
      }

      if (player) {
        // Cancel video buffering.
        player.src = '';
      }
    } else if (enablePlayback && player) {
       loadVideo();
    }
  });
  const onMouseEnter = () => {
    if (playbackOnIconHover) {
      enablePlayback = true;
    }
  };

  const onMouseLeave = () => {
    if (playbackOnIconHover) {
      enablePlayback = false;
    }
  };
</script>

{#if enablePlayback}
  <video
    bind:this={player}
    class="h-full w-full object-cover"
    class:rounded-xl={curve}
    muted
    autoplay
    loop
    onplay={() => {
      loading = false;
      error = false;
    }}
    onerror={() => {
      if (!player?.src) {
        // Do not show error when the URL is empty.
        return;
      }
      error = true;
      loading = false;
    }}
    ontimeupdate={({ currentTarget }) => {
      const remaining = currentTarget.duration - currentTarget.currentTime;
      remainingSeconds = Math.min(
        Math.ceil(Number.isNaN(remaining) ? Number.POSITIVE_INFINITY : remaining),
        durationInSeconds,
      );
    }}
  ></video>
{/if}

<div
  class="absolute end-0 top-0 flex place-items-center gap-1 text-xs font-medium text-white text-shadow-[1px_1px_6px_rgb(0_0_0)]"
>
  {#if showTime}
    <span class="pt-2">
      {#if remainingSeconds < 60}
        {Duration.fromObject({ seconds: remainingSeconds }).toFormat('m:ss')}
      {:else if remainingSeconds < 3600}
        {Duration.fromObject({ seconds: remainingSeconds }).toFormat('mm:ss')}
      {:else}
        {Duration.fromObject({ seconds: remainingSeconds }).toFormat('h:mm:ss')}
      {/if}
    </span>
  {/if}

  <!-- svelte-ignore a11y_no_static_element_interactions -->
  <span class="pe-2 pt-2 drop-shadow-[1px_1px_6px_rgb(0_0_0)]" onmouseenter={onMouseEnter} onmouseleave={onMouseLeave}>
    {#if enablePlayback}
      {#if loading}
        <LoadingSpinner />
      {:else if error}
        <Icon icon={mdiAlertCircleOutline} size="24" class="text-red-600" />
      {:else}
        <Icon icon={pauseIcon} size="24" />
      {/if}
    {:else}
      <Icon icon={playIcon} size="24" />
    {/if}
  </span>
</div>
