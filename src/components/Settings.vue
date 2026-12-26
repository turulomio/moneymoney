<template>
    <v-card v-show="store.logged" class="mx-auto px-5" width="50%" flat>
        <h1 class="mb-4">{{ t("Settings") }}</h1>
        <v-form ref="form" v-model="form_valid">
            <v-tabs bg-color="secondary" v-model="tab" grow>
                <v-tab key="profile"><v-icon start>mdi-face-man-profile</v-icon>{{ t('Profile') }}</v-tab>
                <v-tab key="amounts"><v-icon start>mdi-currency-usd</v-icon>{{ t('Amounts to invest') }}</v-tab>
                <v-tab key="local_settings"><v-icon start>mdi-map-marker</v-icon>{{ t('Local preferences') }}</v-tab>
                <v-tab data-test="Settings_TabInvestingCom" key="investing_com"><v-icon start>mdi-domain</v-icon>{{ t('Investing.com') }}</v-tab>
            </v-tabs>
            <v-window v-model="tab">
                <v-window-item key="profile">
                    <v-card class="mx-auto pa-6 mt-3">
                        <v-card-title>{{ t('Profile settings') }}</v-card-title>
                        <v-text-field data-test="Settings_FirstName" v-model="new_profile.first_name" :label="t('Set your name')" :placeholder="t('Set your name')" :rules="RulesString(200, true)" counter="200" />
                        <v-text-field data-test="Settings_LastName" v-model="new_profile.last_name" :label="t('Set your last name')" :placeholder="t('Set your last name')" :rules="RulesString(200, true)" counter="200" />
                        <v-text-field v-model="new_profile.email" :label="t('Set your email')" :placeholder="t('Set your email')" :rules="RulesEmail(true)" counter="200" />
                        <v-text-field type="password" v-model="new_profile.newp" :label="t(`Set your new password. Leave empty if you don't want to change it`)" :placeholder="t('Set your password')" :rules="RulesPassword(40, false)" counter="40" />
                        <v-text-field type="password" v-model="dupnewp" :label="t(`Set your new password. Leave empty if you don't want to change it`)" :placeholder="t('Set your password')" :rules="RulesPassword(40, false)" counter="40" />
                    </v-card>
                </v-window-item>
                <v-window-item key="amounts">
                    <v-card class="mx-auto pa-6 mt-3">
                        <v-card-title>{{ t('Amount to invest') }}</v-card-title>
                        <v-text-field v-model.number="new_profile.invest_amount_1" :label="t('First amount to invest')" :placeholder="t('First amount to invest')" :rules="RulesInteger(10, true)" counter="10" />
                        <v-text-field v-model.number="new_profile.invest_amount_2" :label="t('Second amount to invest')" :placeholder="t('Second amount to invest')" :rules="RulesInteger(10, true)" counter="10" />
                        <v-text-field v-model.number="new_profile.invest_amount_3" :label="t('Third amount to invest')" :placeholder="t('Third amount to invest')" :rules="RulesInteger(10, true)" counter="10" />
                        <v-text-field v-model.number="new_profile.invest_amount_4" :label="t('Fourth amount to invest')" :placeholder="t('Fourth amount to invest')" :rules="RulesInteger(10, true)" counter="10" />
                        <v-text-field v-model.number="new_profile.invest_amount_5" :label="t('Fifth amount to invest')" :placeholder="t('Fifth amount to invest')" :rules="RulesInteger(10, true)" counter="10" />
                    </v-card>
                    <v-card class="mx-auto pa-6 mt-3">
                        <v-text-field v-model.number="example_invested" :step="1000" :label="t('Example. Invested amount')" :placeholder="t('Example. Invested amount')" :rules="RulesInteger(10, true)" counter="10" />
                        <p>{{ example_amount_to_invest }}</p>
                    </v-card>
                </v-window-item>
                <v-window-item key="local_settings">
                    <v-card class="mx-auto pa-6 mt-3">
                        <v-card-title>{{ t('Personal preferences') }}</v-card-title>
                        <v-autocomplete :items="store.currencies" v-model="new_profile.currency" :label="t('Select your local currency')" item-title="fullname" item-value="code" :rules="RulesSelection(true)" />
                        <v-autocomplete :items="timezones" v-model="new_profile.zone" :label="t('Select your localtime zone')" :rules="RulesSelection(true)" />
                    </v-card>
                </v-window-item>
                <v-window-item key="investing_com">
                    <v-card class="mx-auto pa-6 mt-3">
                        <v-card-title>{{ t('Investing.com portfolio settings') }}</v-card-title>
                        <v-alert class="mb-4" type="info" variant="outlined" density="compact">{{ t('In Investing.com portfolio, open browser Developer Tools (Network tab), click CSV Export, right-click the Export GET request, select Copy as cURL, and paste it below.') }}</v-alert>
                        <v-textarea data-test="Settings_InvestingComCurl" v-model="new_profile.investing_com_curl" :label="t('Set your Investing.com cURL command')" placeholder="curl 'https://es.investing.com/portfolio/service/Export?portfolio_id=...&exptype=csv' -H 'User-Agent: ...' -H 'Referer: ...' -H 'Cookie: ...'" rows="10" auto-grow :rules="RulesString(20000, false)" counter="20000" />
                    </v-card>
                </v-window-item>
            </v-window>
            <div class="mx-auto pa-5 text-center">
                <v-btn data-test="Settings_ButtonSave" color="error" @click="save_settings()">{{ t("Save settings") }}</v-btn>
            </div>
        </v-form>
    </v-card>
</template>

<script setup>
import { ref, watch, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { useI18n } from 'vue-i18n'
import axios from 'axios'
import { useStore, amount_to_invest } from '@/store'
import { RulesSelection, RulesEmail, RulesInteger, RulesPassword, RulesString, f } from 'vuetify_rules'
import { useDialogs } from '@/composables/useDialogs'

/**
 * Global Pinia store instance.
 */
const store = useStore()

/**
 * Vue router instance.
 */
const router = useRouter()

/**
 * Internationalization translation helper.
 * @type {{ t: Function }}
 */
const { t } = useI18n()

/**
 * Dialog alert composable helper.
 */
const { alert: myAlert } = useDialogs()

/**
 * Form element reference.
 * @type {import('vue').Ref<any>}
 */
const form = ref(null)

/**
 * Form validation state.
 * @type {import('vue').Ref<boolean>}
 */
const form_valid = ref(true)

/**
 * Currently active settings tab index.
 * @type {import('vue').Ref<number>}
 */
const tab = ref(0)

/**
 * Available IANA timezone identifiers loaded from `/timezones/`.
 * @type {import('vue').Ref<string[]>}
 */
const timezones = ref([])

/**
 * Editable copy of the authenticated user's profile, including `investing_com_curl` and optional `newp`.
 * @type {import('vue').Ref<Object>}
 */
const new_profile = ref(Object.assign({}, store.profile, { newp: '' }))

/**
 * Repeated password confirmation input.
 * @type {import('vue').Ref<string>}
 */
const dupnewp = ref('')

/**
 * Example invested amount input used to preview the recommended investment tier.
 * @type {import('vue').Ref<number>}
 */
const example_invested = ref(0)

/**
 * Formatted preview string showing the recommended amount to invest.
 * @type {import('vue').Ref<string|number>}
 */
const example_amount_to_invest = ref(0)

/**
 * Loading state while fetching available timezones from the backend.
 * @type {import('vue').Ref<boolean>}
 */
const loading = ref(false)

/**
 * Updates the recommended investment amount preview whenever `example_invested` changes.
 */
watch(example_invested, () => {
    example_amount_to_invest.value = f(t('Recomended amount to invest: [0]'), [amount_to_invest(example_invested.value)])
})

/**
 * Validates form fields and password confirmation, saves updated profile settings
 * (including `investing_com_curl`) via `PUT /profile/`, refreshes store profile, and navigates home.
 * @returns {Promise<void>}
 */
async function save_settings() {
    if (new_profile.value.newp !== dupnewp.value) {
        await myAlert(t('Passwords must be equal'))
        return
    }

    if (form_valid.value !== true) {
        form.value?.validate()
        return
    }

    const successMessage = t('Settings saved')
    axios.put(`${store.apiroot}/profile/`, new_profile.value)
        .then(async () => {
            await myAlert(successMessage)
            new_profile.value.newp = ''
            store.updateProfile()
                .then(() => {
                    router.push({ name: 'home' })
                })
        })
}

/**
 * Loads the list of available timezones from `/timezones/`.
 * @returns {Promise<void>}
 */
function load_timezones() {
    loading.value = true
    return axios.get(`${store.apiroot}/timezones/`)
        .then((resTimezones) => {
            timezones.value = resTimezones.data
        })
        .finally(() => {
            loading.value = false
        })
}

/**
 * Fetch timezones when the component is mounted.
 */
onMounted(() => {
    load_timezones()
})
</script>
