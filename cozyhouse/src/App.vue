<template>
  <div class="app">
    <Header></Header>
    <About></About>
    <Content :petsModalContent="petsModalContent" @openPopup="openPopup"></Content>
    <Help></Help>
    <Donate></Donate>
    <Footer></Footer>
    <MyModal v-for="petModalContent in petsModalContent" v-show="petModalContent.modalShowStatus" :key="petModalContent.id" v-model:modalShowStatus="petModalContent.modalShowStatus">
      <PetModalContent :petModalContent="petModalContent" :key="petModalContent.id" @closePopup="closePopup"/>
    </MyModal>
  </div>
</template>

<script>
  import Header from './components/Header.vue'
  import About from './components/About.vue'
  import Content from './components/Content.vue'
  import Help from './components/Help.vue'
  import Donate from './components/Donate.vue'
  import Footer from './components/Footer.vue'
  import PetModalContent from './components/PetModalContent.vue'
  import MyModal from './components/UI/MyModal.vue'
  import { petsModalContent } from './data/petsInfo'
  export default {
    components: {
      Header,
      About,
      Content,
      Help,
      Donate,
      Footer,
      PetModalContent,
      MyModal,
    },
    data() {
      return {
        petsModalContent: petsModalContent,
      }
    },
    methods: {
      openPopup(popupID) {
        let currentPopup = this.petsModalContent.find(item => item.id === popupID);
        currentPopup.modalShowStatus = true;
      },
      closePopup(popupID) {
        let currentPopup = this.petsModalContent.find(item => item.id === popupID);
        currentPopup.modalShowStatus = false;
      }
    }
  }
</script>

<style>

*{
  padding: 0;
  margin: 0;
  font-family: Georgia, sans-serif;
}

</style>