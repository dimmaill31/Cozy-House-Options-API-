<template>
    <div class="content__card">
    <img :src="petModalContent.petImg" :alt="petModalContent.name">
        <p class="content__card-text">
            {{ petModalContent.name }}
        </p>
        <MyButton class="content__card-btn" @click="openPopup">
            Learn more
        </MyButton>
    </div>
</template>

<script>
    export default {
        props: {
            petModalContent: {
                type: Object,
                required: true,
            }
        },
        methods: {
            openPopup() {
                this.$emit('openPopup', this.petModalContent.id)
            }
        }   
    }
</script>

<style scoped>

.content__card{
    background-color: #FAFAFA;
    border-radius: 9px;
    height: 435px;
}

.content__card-text{
    color: #545454;
    font-size: 20px;
    font-weight: 400;
    line-height: 100%;
    margin-left: 98px;
    margin-bottom: 45px;
}

.content__card-btn{
    color: #292929;
    background-color: transparent;
    border: 2px solid #F1CDB3;
    border-radius: 100px;
    padding: 15px 45px;
    font-size: 17px;
    font-weight: 400;
    line-height: 130%;
    margin-left: 41.5px;
}

.content__card-btn:hover{
    background-color: #FDDCC4;
    transition: opacity 0.3s ease;
    cursor: pointer;
}

</style>