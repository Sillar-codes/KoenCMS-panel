<template>
  <span class="text-nowrap">
    <feather-icon
        :id="`row-${data.item.id}-images`"
        icon="ImageIcon"
        size="16"
        @click="$router.push({ name: routerName, params: { id: data.item.id }})"/>
    <b-tooltip title="Images" class="cursor-pointer" :target="`row-${data.item.id}-images`" v-if="!tooltipNotVisible"/>
  </span>
</template>

<script>
import {BTooltip} from "bootstrap-vue";

export default {
  name: "ImagesButtonTable",
  components: {BTooltip},
  props: ["data", "routerName", "tooltipNotVisible"]
}
</script>
