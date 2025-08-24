<template>
    <Swiper class="content__cards" :slides-per-view="3" :space-between="0">
        <SwiperSlide v-for="petModalContent in petsModalContent" :key="petModalContent.id">
            <ContentCard :key="petModalContent.id" :petModalContent="petModalContent" @openPopup="openPopup"/>
        </SwiperSlide>
    </Swiper>
</template>

<script>
    import ContentCard from './ContentCard.vue';
    import { Swiper, SwiperSlide } from 'swiper/vue';
    import 'swiper/css';
    import 'swiper/css/navigation';
    export default {
        components: {
            ContentCard,
            Swiper,
            SwiperSlide,
        },
        props: {
            petsModalContent: {
                type: Array,
                required: true,
            }
        },
        methods: {
            openPopup(popupID) {
                this.$emit('openPopup', popupID)
            }
        }
    }
</script>

<style scoped>

.content__cards{
    padding-top: 60px;
    padding-left: 53px;
    display: flex;
    max-width: 1094px;
    width: 100%;
    justify-content: space-between;
}

</style>