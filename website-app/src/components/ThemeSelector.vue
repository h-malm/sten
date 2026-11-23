<template>
    <div :class="`theme-${selectedTheme}`">
        <div class="theme-menu">
            <button class="nav-item button-border3-hover">
                Themes
            </button>
            <div class="theme-dropdown ">
                <div v-for=" theme in themes " @click="selectedTheme( theme.themeClass )" class="theme-item">
                    <h3>{{ theme.name }}</h3>
                </div>
            </div>
        </div>
    </div>

</template>

<script setup lang="ts">
const themes = [
    { name: 'OG', themeClass: 'og' },
    { name: 'Ween', themeClass: 'ween' },
    { name: 'Text', themeClass: 'linemode' },
    { name: '´Tis the season', themeClass: 'christmas' },
];

function selectedTheme( theme: string ) {
    document.body.className = `theme-${theme}`
};
</script>