<script setup lang="ts">
import {uuid4} from "@/utils/uuid";

interface Props {
  submit: (e: Event) => void;
  method?: string;
  id?: string;

}

const props = withDefaults(defineProps<Props>(), {
  method: () => 'post',
  id: () => uuid4(),

})
const handleSubmit = (e: Event) => {
  const form = e.target as HTMLFormElement;
  if (form.checkValidity()) {
    props.submit(e);
  } else {

    form.reportValidity();
  }
};

</script>

<template>
  <form @submit.prevent="handleSubmit" :method="props.method">

    <slot></slot>
  </form>
</template>

<style scoped lang="scss">

</style>