<script setup>
    import { useUserStore } from '../store/user'
    const user = useUserStore()

</script>
<template>
    <h1>Home Page</h1>
    <p>Token: {{ user.token }}</p>
</template>