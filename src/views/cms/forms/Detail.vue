<template>
  <b-card>
    <b-row>
      <b-col cols="12" md="12" lg="12">
        <div class="d-flex">
          <feather-icon icon="TabletIcon" size="20"/>
          <h4 class="mb-0 mt-0 ml-50">Form Information</h4>
        </div>
      </b-col>
      <b-col cols="12" md="6" lg="6" class="pt-1">
        <b-card no-body class="border pl-1 pt-1 mb-1">
          <table class="mt-2 mt-xl-0 w-100">
            <tr class="border-bottom">
              <th class="pb-50"><strong>Date</strong></th>
              <td class="pb-50">
                <date-time-column-table :data="dataInfo.created_date"></date-time-column-table>
              </td>
            </tr>
            <tr class="border-bottom">
              <th class="py-50"><strong>First Name</strong></th>
              <td class="py-50">{{ dataInfo.first_name }}</td>
            </tr>
            <tr class="border-bottom">
              <th class="py-50"><strong>Last Name</strong></th>
              <td class="py-50">{{ dataInfo.last_name }}</td>
            </tr>
            <tr class="border-bottom">
              <th class="py-50"><strong>Phone</strong></th>
              <td class="py-50">{{ dataInfo.phone }}</td>
            </tr>
            <tr class="border-bottom">
              <th class="py-50"><strong>Email</strong></th>
              <td class="py-50">{{ dataInfo.email }}</td>
            </tr>
            <tr class="border-bottom">
              <th class="py-50"><strong>State</strong></th>
              <td class="py-50">{{ dataInfo.state }}</td>
            </tr>
            <tr class="border-bottom">
              <th class="py-50"><strong>Address</strong></th>
              <td class="py-50">{{ dataInfo.address }}</td>
            </tr>
            <tr class="border-bottom">
              <th class="py-50"><strong>Referral</strong></th>
              <td class="py-50">{{ dataInfo.referral }}</td>
            </tr>
            <tr class="border-bottom">
              <th class="py-50"><strong>Services</strong></th>
              <td class="py-50">{{ dataInfo.services }}</td>
            </tr>
            <tr class="border-bottom">
              <th class="py-50"><strong>Consultation Person</strong></th>
              <td class="py-50">{{ dataInfo.consultation_person }}</td>
            </tr>
            <tr class="border-bottom">
              <th class="py-50"><strong>Design Choice</strong></th>
              <td class="py-50">{{ dataInfo.design_choice }}</td>
            </tr>
            <tr class="border-bottom">
              <th class="py-50"><strong>Project Start</strong></th>
              <td class="py-50">{{ dataInfo.project_start }}</td>
            </tr>
            <tr class="border-top">
              <th class="py-50"><strong>Construction Budget</strong></th>
              <td class="py-50">{{ dataInfo.construction_budget }}</td>
            </tr>
          </table>
        </b-card>
      </b-col>
      <b-col cols="12" md="6" lg="6" class="pt-1">
        <b-card no-body class="border pl-1 pt-1 mb-1">
          <table class="mt-2 mt-xl-0 w-100">
            <tr class="border-bottom">
              <th class="pb-50"><strong>Basement Status</strong></th>
              <td class="pb-50">{{ dataInfo.basement_status }}</td>
            </tr>
            <tr class="border-bottom">
              <th class="py-50"><strong>Home Style</strong></th>
              <td class="py-50">{{ dataInfo.home_style }}</td>
            </tr>
            <tr class="border-bottom">
              <th class="py-50"><strong>Home Style Other</strong></th>
              <td class="py-50">{{ dataInfo.home_style_other }}</td>
            </tr>
            <tr class="border-bottom">
              <th class="py-50"><strong>Home Age</strong></th>
              <td class="py-50">{{ dataInfo.home_age }}</td>
            </tr>
            <tr class="border-bottom">
              <th class="py-50"><strong>SqFt</strong></th>
              <td class="py-50">{{ dataInfo.sq_ft }}</td>
            </tr>
            <tr class="border-bottom">
              <th class="py-50"><strong>SqFt Basement</strong></th>
              <td class="py-50">{{ dataInfo.sq_ft_basement }}</td>
            </tr>
            <tr class="border-bottom">
              <th class="py-50"><strong>Hoa Status</strong></th>
              <td class="py-50">{{ dataInfo.hoa_status }}</td>
            </tr>
            <tr class="border-bottom">
              <th class="py-50"><strong>Water Service</strong></th>
              <td class="py-50">{{ dataInfo.water_service }}</td>
            </tr>
            <tr class="border-bottom">
              <th class="py-50"><strong>Sewer Service</strong></th>
              <td class="py-50">{{ dataInfo.sewer_service }}</td>
            </tr>
            <tr class="border-bottom">
              <th class="py-50"><strong>Gas Service</strong></th>
              <td class="py-50">{{ dataInfo.gas_service }}</td>
            </tr>
            <tr class="border-bottom">
              <th class="py-50"><strong>Second Egress</strong></th>
              <td class="py-50">{{ dataInfo.second_egress }}</td>
            </tr>
            <tr class="border-top">
              <th class="py-50"><strong>Schedule Details</strong></th>
              <td class="py-50">{{ dataInfo.schedule_details }}</td>
            </tr>
          </table>
        </b-card>
      </b-col>
      <b-col cols="12" md="6" lg="6">
        <div class="d-flex pb-1">
          <feather-icon icon="TabletIcon" size="20"/>
          <h4 class="mb-0 mt-0 ml-50">Design Services</h4>
        </div>
        <b-card no-body class="border pl-1 pt-1 mb-1">
          <table class="mt-2 mt-xl-0 w-100">
            <tr class="border-bottom" v-for="data in dataInfo.design_services" :key="data.id">
              <td class="pb-50">{{ data.description }}</td>
            </tr>
          </table>
        </b-card>
      </b-col>
      <b-col cols="12" md="6" lg="6">
        <div class="d-flex pb-1">
          <feather-icon icon="TabletIcon" size="20"/>
          <h4 class="mb-0 mt-0 ml-50">Wish List</h4>
        </div>
        <b-card no-body class="border pl-1 pt-1 mb-1">
          <table class="mt-2 mt-xl-0 w-100">
            <tr class="border-bottom" v-for="data in dataInfo.wish_list" :key="data.id">
              <td class="pb-50">{{ data.description }}</td>
            </tr>
          </table>
        </b-card>
      </b-col>
    </b-row>
    <Overlay :busy="busy"></Overlay>
  </b-card>
</template>

<script>
import {
  BCard, BRow, BCol, BForm, BFormGroup, BFormInput, BButton, BFormInvalidFeedback, BAvatar, BTab,
} from 'bootstrap-vue'
import {ValidationProvider, ValidationObserver} from 'vee-validate'
import {required, email} from '@validations'
import vSelect from 'vue-select'
import store from "@/store"
import storeModule from "@/views/cms/forms/store"
import router from '@/router'
import Overlay from "@/components/Overlay.vue"
import ActionButtons from "@/components/Form/ActionButtons.vue"
import {useToast} from 'vue-toastification/composition'
import {avatarText, getApiFile, statusOptions, yesNoOptions} from "@core/utils/filter"
import {onUnmounted, ref} from '@vue/composition-api'
import {toastMessage} from "@core/utils/utils"
import DateTimeColumnTable from "@/components/Table/DateTimeColumnTable.vue";

export default {
  components: {
    BTab,
    DateTimeColumnTable,
    BAvatar,
    BCard,
    BRow,
    BCol,
    BForm,
    BFormGroup,
    BFormInput,
    BButton,
    BFormInvalidFeedback,

    vSelect,
    ActionButtons,
    Overlay,

    ValidationProvider,
    ValidationObserver,
  },
  props: {},
  data() {
    return {
      required,
      email,
    }
  },
  setup() {
    const STORE_MODULE_NAME = 'store'
    if (!store.hasModule(STORE_MODULE_NAME)) {
      store.registerModule(STORE_MODULE_NAME, storeModule)
    }
    onUnmounted(() => {
      if (store.hasModule(STORE_MODULE_NAME)) {
        store.unregisterModule(STORE_MODULE_NAME)
      }
    })

    const toast = useToast()
    const busy = ref(false)

    const dataInfo = ref({})

    if (router.currentRoute.params.id > 0) {
      busy.value = true
      store.dispatch('store/fetchItem', {id: router.currentRoute.params.id > 0 ? router.currentRoute.params.id : 0}).then(response => {
        dataInfo.value = response.data.data
      }).catch(error => {
        toastMessage(toast, 'danger', error.response.data.message)
        if (error.response.status === 403) {
          router.push({name: 'cms-language-list'})
        }
      }).finally(message => {
        busy.value = false
      })
    }

    return {
      busy,
      dataInfo,

      statusOptions,
      yesNoOptions,

      getApiFile,
      avatarText,
    }
  },
}
</script>

<style lang="scss">
@import '@core/scss/vue/libs/vue-select.scss';
</style>
