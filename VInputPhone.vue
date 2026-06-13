<script setup lang="ts">
import {ref, watch} from "vue";
import {uuid4} from '@/utils/uuid';

interface Props {
  modelValue: string | number | any,
  label: string,
  name?: string,
  id?: string,
  className?: string,
  required?: boolean,
}

const props = withDefaults(defineProps<Props>(), {
  id: () => uuid4(),
  name: () => uuid4(),
  className: () => ''
})
const emit = defineEmits<{
  "update:modelValue": [value: string | number],
}>()

// локальное состояние
const value = ref(props.modelValue)

// Функция форматирования (вынесена отдельно)
const formatPhone = (phoneValue: string) => {
  if (!phoneValue) return;

  let matrix = '+###############';

  // Берём только цифры
  let val = phoneValue.replace(/\D/g, '');

  // Исправляем неправильный ввод для Казахстана / России
  if (val.startsWith('87') || val.startsWith('89')) {
    val = '7' + val.slice(1);
  }

  let flagEl = document.querySelector(`#${props.id}`)?.parentNode?.querySelector('.phone-flag');
  if (flagEl) {
    flagEl.textContent = '';
  }

  const maskList = [
    {"code": "+247 ####", "country": "Ascension Island", "flag": "🇦🇨"},
    {"code": "+290 ####", "country": "Saint Helena", "flag": "🇸🇭"},
    {"code": "+290 ####", "country": "Saint Helena", "flag": "🇸🇭"},
    {"code": "+683 ####", "country": "Niue", "flag": "🇳🇺"},
    {"code": "+690 ####", "country": "Tokelau", "flag": "🇹🇰"},
    {"code": "+500 #####", "country": "Falkland Islands", "flag": "🇫🇰"},
    {"code": "+676 #####", "country": "Tonga", "flag": "🇹🇴"},
    {"code": "+677 #####", "country": "Solomon Islands", "flag": "🇸🇧"},
    {"code": "+678 #####", "country": "Vanuatu", "flag": "🇻🇺"},
    {"code": "+688 2####", "country": "Tuvalu", "flag": "🇹🇻"},
    {"code": "+49 ### ###", "country": "Germany", "flag": "🇩🇪"},
    {"code": "+682 ## ###", "country": "Cook Islands", "flag": "🇨🇰"},
    {"code": "+686 ## ###", "country": "Kiribati", "flag": "🇰🇮"},
    {"code": "+688 90####", "country": "Tuvalu", "flag": "🇹🇻"},
    {"code": "+95 ### ###", "country": "Myanmar", "flag": "🇲🇲"},
    {"code": "+298 ### ###", "country": "Faroe Islands", "flag": "🇫🇴"},
    {"code": "+376 ### ###", "country": "Andorra", "flag": "🇦🇩"},
    {"code": "+387 ## ####", "country": "Bosnia and Herzegovina", "flag": "🇧🇦"},
    {"code": "+508 ## ####", "country": "Saint Pierre and Miquelon", "flag": "🇵🇲"},
    {"code": "+597 ### ###", "country": "Suriname", "flag": "🇸🇷"},
    {"code": "+672 1## ###", "country": "Norfolk Island", "flag": "🇳🇫"},
    {"code": "+672 3## ###", "country": "Antarctica", "flag": "🇦🇶"},
    {"code": "+681 ## ####", "country": "Wallis and Futuna", "flag": "🇼🇫"},
    {"code": "+685 ## ####", "country": "Samoa", "flag": "🇼🇸"},
    {"code": "+687 ## ####", "country": "New Caledonia", "flag": "🇳🇨"},
    {"code": "+850 ### ###", "country": "North Korea", "flag": "🇰🇵"},
    {"code": "+230 ### ####", "country": "Mauritius", "flag": "🇲🇺"},
    {"code": "+239 ## #####", "country": "São Tomé and Príncipe", "flag": "🇸🇹"},
    {"code": "+245 # ######", "country": "Guinea-Bissau", "flag": "🇬🇼"},
    {"code": "+246 ### ####", "country": "British Indian Ocean Territory", "flag": "🇮🇴"},
    {"code": "+263 # ######", "country": "Zimbabwe", "flag": "🇿🇼"},
    {"code": "+269 ## #####", "country": "Comoros", "flag": "🇰🇲"},
    {"code": "+297 ### ####", "country": "Aruba", "flag": "🇦🇼"},
    {"code": "+299 ## ## ##", "country": "Greenland", "flag": "🇬🇱"},
    {"code": "+354 ### ####", "country": "Iceland", "flag": "🇮🇸"},
    {"code": "+372 ### ####", "country": "Estonia", "flag": "🇪🇪"},
    {"code": "+387 ## #####", "country": "Bosnia and Herzegovina", "flag": "🇧🇦"},
    {"code": "+49 ### ## ##", "country": "Germany", "flag": "🇩🇪"},
    {"code": "+501 ### ####", "country": "Belize", "flag": "🇧🇿"},
    {"code": "+507 ### ####", "country": "Panama", "flag": "🇵🇦"},
    {"code": "+592 ### ####", "country": "Guyana", "flag": "🇬🇾"},
    {"code": "+597 ### ####", "country": "Suriname", "flag": "🇸🇷"},
    {"code": "+599 ### ####", "country": "Curaçao", "flag": "🇨🇼"},
    {"code": "+599 ### ####", "country": "Caribbean Netherlands", "flag": "🇧🇶"},
    {"code": "+599 ### ####", "country": "Sint Maarten", "flag": "🇸🇽"},
    {"code": "+60 # ### ###", "country": "Malaysia", "flag": "🇲🇾"},
    {"code": "+62 ## ### ##", "country": "Indonesia", "flag": "🇮🇩"},
    {"code": "+65 #### ####", "country": "Singapore", "flag": "🇸🇬"},
    {"code": "+670 ### ####", "country": "East Timor", "flag": "🇹🇱"},
    {"code": "+673 ### ####", "country": "Brunei", "flag": "🇧🇳"},
    {"code": "+674 ### ####", "country": "Nauru", "flag": "🇳🇷"},
    {"code": "+677 ### ####", "country": "Solomon Islands", "flag": "🇸🇧"},
    {"code": "+678 ## #####", "country": "Vanuatu", "flag": "🇻🇺"},
    {"code": "+679 ## #####", "country": "Fiji", "flag": "🇫🇯"},
    {"code": "+680 ### ####", "country": "Palau", "flag": "🇵🇼"},
    {"code": "+689 ## ## ##", "country": "French Polynesia", "flag": "🇵🇫"},
    {"code": "+691 ### ####", "country": "Micronesia", "flag": "🇫🇲"},
    {"code": "+692 ### ####", "country": "Marshall Islands", "flag": "🇲🇭"},
    {"code": "+95 # ### ###", "country": "Myanmar", "flag": "🇲🇲"},
    {"code": "+960 ### ####", "country": "Maldives", "flag": "🇲🇻"},
    {"code": "+220 ### ## ##", "country": "Gambia", "flag": "🇬🇲"},
    {"code": "+232 ## ######", "country": "Sierra Leone", "flag": "🇸🇱"},
    {"code": "+234 ## ### ##", "country": "Nigeria", "flag": "🇳🇬"},
    {"code": "+237 #### ####", "country": "Cameroon", "flag": "🇨🇲"},
    {"code": "+238 ### ## ##", "country": "Cape Verde", "flag": "🇨🇻"},
    {"code": "+248 # ### ###", "country": "Seychelles", "flag": "🇸🇨"},
    {"code": "+252 # ### ###", "country": "Somalia", "flag": "🇸🇴"},
    {"code": "+252 # ### ###", "country": "Somalia", "flag": "🇸🇴"},
    {"code": "+265 1 ### ###", "country": "Malawi", "flag": "🇲🇼"},
    {"code": "+291 # ### ###", "country": "Eritrea", "flag": "🇪🇷"},
    {"code": "+350 ### #####", "country": "Gibraltar", "flag": "🇬🇮"},
    {"code": "+356 #### ####", "country": "Malta", "flag": "🇲🇹"},
    {"code": "+372 #### ####", "country": "Estonia", "flag": "🇪🇪"},
    {"code": "+373 #### ####", "country": "Moldova", "flag": "🇲🇩"},
    {"code": "+47 ### ## ###", "country": "Norway", "flag": "🇳🇴"},
    {"code": "+49 ### ## ###", "country": "Germany", "flag": "🇩🇪"},
    {"code": "+504 #### ####", "country": "Honduras", "flag": "🇭🇳"},
    {"code": "+505 #### ####", "country": "Nicaragua", "flag": "🇳🇮"},
    {"code": "+506 #### ####", "country": "Costa Rica", "flag": "🇨🇷"},
    {"code": "+52 ## ## ####", "country": "Mexico", "flag": "🇲🇽"},
    {"code": "+53 # ### ####", "country": "Cuba", "flag": "🇨🇺"},
    {"code": "+599 9### ####", "country": "Curaçao", "flag": "🇨🇼"},
    {"code": "+60 ## ### ###", "country": "Malaysia", "flag": "🇲🇾"},
    {"code": "+62 ## ### ###", "country": "Indonesia", "flag": "🇮🇩"},
    {"code": "+64 ## ### ###", "country": "New Zealand", "flag": "🇳🇿"},
    {"code": "+66 ## ### ###", "country": "Thailand", "flag": "🇹🇭"},
    {"code": "+670 77# #####", "country": "East Timor", "flag": "🇹🇱"},
    {"code": "+670 78# #####", "country": "East Timor", "flag": "🇹🇱"},
    {"code": "+850 #### ####", "country": "North Korea", "flag": "🇰🇵"},
    {"code": "+852 #### ####", "country": "Hong Kong", "flag": "🇭🇰"},
    {"code": "+853 #### ####", "country": "Macau", "flag": "🇲🇴"},
    {"code": "+886 #### ####", "country": "Taiwan", "flag": "🇹🇼"},
    {"code": "+95 ## ### ###", "country": "Myanmar", "flag": "🇲🇲"},
    {"code": "+961 # ### ###", "country": "Lebanon", "flag": "🇱🇧"},
    {"code": "+965 #### ####", "country": "Kuwait", "flag": "🇰🇼"},
    {"code": "+967 # ### ###", "country": "Yemen", "flag": "🇾🇪"},
    {"code": "+973 #### ####", "country": "Bahrain", "flag": "🇧🇭"},
    {"code": "+974 #### ####", "country": "Qatar", "flag": "🇶🇦"},
    {"code": "+975 # ### ###", "country": "Bhutan", "flag": "🇧🇹"},
    {"code": "+1 ### ### ####", "country": "United States", "flag": "🇺🇸"},
    {"code": "+1 242 ### ####", "country": "Bahamas", "flag": "🇧🇸"},
    {"code": "+1 246 ### ####", "country": "Barbados", "flag": "🇧🇧"},
    {"code": "+1 264 ### ####", "country": "Anguilla", "flag": "🇦🇮"},
    {"code": "+1 268 ### ####", "country": "Antigua and Barbuda", "flag": "🇦🇬"},
    {"code": "+1 284 ### ####", "country": "British Virgin Islands", "flag": "🇻🇬"},
    {"code": "+1 340 ### ####", "country": "US Virgin Islands", "flag": "🇻🇮"},
    {"code": "+1 345 ### ####", "country": "Cayman Islands", "flag": "🇰🇾"},
    {"code": "+1 441 ### ####", "country": "Bermuda", "flag": "🇧🇲"},
    {"code": "+1 473 ### ####", "country": "Grenada", "flag": "🇬🇩"},
    {"code": "+1 649 ### ####", "country": "Turks and Caicos Islands", "flag": "🇹🇨"},
    {"code": "+1 664 ### ####", "country": "Montserrat", "flag": "🇲🇸"},
    {"code": "+1 670 ### ####", "country": "Northern Mariana Islands", "flag": "🇲🇵"},
    {"code": "+1 671 ### ####", "country": "Guam", "flag": "🇬🇺"},
    {"code": "+1 684 ### ####", "country": "American Samoa", "flag": "🇦🇸"},
    {"code": "+1 721 ### ####", "country": "Sint Maarten", "flag": "🇸🇽"},
    {"code": "+1 758 ### ####", "country": "Saint Lucia", "flag": "🇱🇨"},
    {"code": "+1 767 ### ####", "country": "Dominica", "flag": "🇩🇲"},
    {"code": "+1 784 ### ####", "country": "Saint Vincent and the Grenadines", "flag": "🇻🇨"},
    {"code": "+1 809 ### ####", "country": "Dominican Republic", "flag": "🇩🇴"},
    {"code": "+1 829 ### ####", "country": "Dominican Republic", "flag": "🇩🇴"},
    {"code": "+1 849 ### ####", "country": "Dominican Republic", "flag": "🇩🇴"},
    {"code": "+1 868 ### ####", "country": "Trinidad and Tobago", "flag": "🇹🇹"},
    {"code": "+1 869 ### ####", "country": "Saint Kitts and Nevis", "flag": "🇰🇳"},
    {"code": "+1 876 ### ####", "country": "Jamaica", "flag": "🇯🇲"},
    {"code": "+216 ## ### ###", "country": "Tunisia", "flag": "🇹🇳"},
    {"code": "+218 ## ### ###", "country": "Libya", "flag": "🇱🇾"},
    {"code": "+222 ## ## ####", "country": "Mauritania", "flag": "🇲🇷"},
    {"code": "+223 ## ## ####", "country": "Mali", "flag": "🇲🇱"},
    {"code": "+224 ## ### ###", "country": "Guinea", "flag": "🇬🇳"},
    {"code": "+225 ## ### ###", "country": "Côte d'Ivoire", "flag": "🇨🇮"},
    {"code": "+226 ## ## ####", "country": "Burkina Faso", "flag": "🇧🇫"},
    {"code": "+227 ## ## ####", "country": "Niger", "flag": "🇳🇪"},
    {"code": "+228 ## ### ###", "country": "Togo", "flag": "🇹🇬"},
    {"code": "+229 ## ## ####", "country": "Benin", "flag": "🇧🇯"},
    {"code": "+231 ## ### ###", "country": "Liberia", "flag": "🇱🇷"},
    {"code": "+234 ## ### ###", "country": "Nigeria", "flag": "🇳🇬"},
    {"code": "+236 ## ## ####", "country": "Central African Republic", "flag": "🇨🇫"},
    {"code": "+241 # ## ## ##", "country": "Gabon", "flag": "🇬🇦"},
    {"code": "+252 ## ### ###", "country": "Somalia", "flag": "🇸🇴"},
    {"code": "+254 ### ######", "country": "Kenya", "flag": "🇰🇪"},
    {"code": "+257 ## ## ####", "country": "Burundi", "flag": "🇧🇮"},
    {"code": "+258 ## ### ###", "country": "Mozambique", "flag": "🇲🇿"},
    {"code": "+262 ##### ####", "country": "Réunion", "flag": "🇷🇪"},
    {"code": "+262 ##### ####", "country": "Mayotte", "flag": "🇾🇹"},
    {"code": "+266 # ### ####", "country": "Lesotho", "flag": "🇱🇸"},
    {"code": "+267 ## ### ###", "country": "Botswana", "flag": "🇧🇼"},
    {"code": "+268 ## ## ####", "country": "Eswatini", "flag": "🇸🇿"},
    {"code": "+27 ## ### ####", "country": "South Africa", "flag": "🇿🇦"},
    {"code": "+31 ## ### ####", "country": "Netherlands", "flag": "🇳🇱"},
    {"code": "+32 ### ### ###", "country": "Belgium", "flag": "🇧🇪"},
    {"code": "+33 ### ### ###", "country": "France", "flag": "🇫🇷"},
    {"code": "+34 ### ### ###", "country": "Spain", "flag": "🇪🇸"},
    {"code": "+357 ## ### ###", "country": "Cyprus", "flag": "🇨🇾"},
    {"code": "+36 ### ### ###", "country": "Hungary", "flag": "🇭🇺"},
    {"code": "+370 ### ## ###", "country": "Lithuania", "flag": "🇱🇹"},
    {"code": "+371 ## ### ###", "country": "Latvia", "flag": "🇱🇻"},
    {"code": "+374 ## ### ###", "country": "Armenia", "flag": "🇦🇲"},
    {"code": "+377 ## ### ###", "country": "Monaco", "flag": "🇲🇨"},
    {"code": "+382 ## ### ###", "country": "Montenegro", "flag": "🇲🇪"},
    {"code": "+385 ## ### ###", "country": "Croatia", "flag": "🇭🇷"},
    {"code": "+386 ## ### ###", "country": "Slovenia", "flag": "🇸🇮"},
    {"code": "+389 ## ### ###", "country": "North Macedonia", "flag": "🇲🇰"},
    {"code": "+39 6 698 #####", "country": "Vatican City", "flag": "🇻🇦"},
    {"code": "+40 ## ### ####", "country": "Romania", "flag": "🇷🇴"},
    {"code": "+41 ## ### ####", "country": "Switzerland", "flag": "🇨🇭"},
    {"code": "+45 ## ## ## ##", "country": "Denmark", "flag": "🇩🇰"},
    {"code": "+46 ## ### ####", "country": "Sweden", "flag": "🇸🇪"},
    {"code": "+48 ### ### ###", "country": "Poland", "flag": "🇵🇱"},
    {"code": "+49 ### ## ####", "country": "Germany", "flag": "🇩🇪"},
    {"code": "+502 # ### ####", "country": "Guatemala", "flag": "🇬🇹"},
    {"code": "+503 ## ## ####", "country": "El Salvador", "flag": "🇸🇻"},
    {"code": "+509 ## ## ####", "country": "Haiti", "flag": "🇭🇹"},
    {"code": "+51 ### ### ###", "country": "Peru", "flag": "🇵🇪"},
    {"code": "+56 # #### ####", "country": "Chile", "flag": "🇨🇱"},
    {"code": "+591 # ### ####", "country": "Bolivia", "flag": "🇧🇴"},
    {"code": "+593 # ### ####", "country": "Ecuador", "flag": "🇪🇨"},
    {"code": "+594 ##### ####", "country": "French Guiana", "flag": "🇬🇫"},
    {"code": "+60 ## ### ####", "country": "Malaysia", "flag": "🇲🇾"},
    {"code": "+60 ### ### ###", "country": "Malaysia", "flag": "🇲🇾"},
    {"code": "+61 # #### ####", "country": "Australia", "flag": "🇦🇺"},
    {"code": "+62 ## ### ####", "country": "Indonesia", "flag": "🇮🇩"},
    {"code": "+62 8## ### ###", "country": "Indonesia", "flag": "🇮🇩"},
    {"code": "+64 ### ### ###", "country": "New Zealand", "flag": "🇳🇿"},
    {"code": "+66 ## ### ####", "country": "Thailand", "flag": "🇹🇭"},
    {"code": "+675 ### ## ###", "country": "Papua New Guinea", "flag": "🇵🇬"},
    {"code": "+81 ### ### ###", "country": "Japan", "flag": "🇯🇵"},
    {"code": "+82 ## ### ####", "country": "South Korea", "flag": "🇰🇷"},
    {"code": "+84 ## #### ###", "country": "Vietnam", "flag": "🇻🇳"},
    {"code": "+850 ## ### ###", "country": "North Korea", "flag": "🇰🇵"},
    {"code": "+855 ## ### ###", "country": "Cambodia", "flag": "🇰🇭"},
    {"code": "+856 ## ### ###", "country": "Laos", "flag": "🇱🇦"},
    {"code": "+880 ## ### ###", "country": "Bangladesh", "flag": "🇧🇩"},
    {"code": "+93 ## ### ####", "country": "Afghanistan", "flag": "🇦🇫"},
    {"code": "+94 ## ### ####", "country": "Sri Lanka", "flag": "🇱🇰"},
    {"code": "+961 ## ### ###", "country": "Lebanon", "flag": "🇱🇧"},
    {"code": "+966 # ### ####", "country": "Saudi Arabia", "flag": "🇸🇦"},
    {"code": "+967 ## ### ###", "country": "Yemen", "flag": "🇾🇪"},
    {"code": "+968 ## ### ###", "country": "Oman", "flag": "🇴🇲"},
    {"code": "+971 # ### ####", "country": "United Arab Emirates", "flag": "🇦🇪"},
    {"code": "+972 # ### ####", "country": "Israel", "flag": "🇮🇱"},
    {"code": "+975 17 ### ###", "country": "Bhutan", "flag": "🇧🇹"},
    {"code": "+976 ## ## ####", "country": "Mongolia", "flag": "🇲🇳"},
    {"code": "+977 ## ### ###", "country": "Nepal", "flag": "🇳🇵"},
    {"code": "+993 # ### ####", "country": "Turkmenistan", "flag": "🇹🇲"},
    {"code": "+20 ### ### ####", "country": "Egypt", "flag": "🇪🇬"},
    {"code": "+211 ## ### ####", "country": "South Sudan", "flag": "🇸🇸"},
    {"code": "+212 ## #### ###", "country": "Morocco", "flag": "🇲🇦"},
    {"code": "+213 ## ### ####", "country": "Algeria", "flag": "🇩🇿"},
    {"code": "+218 21 ### ####", "country": "Libya", "flag": "🇱🇾"},
    {"code": "+221 ## ### ####", "country": "Senegal", "flag": "🇸🇳"},
    {"code": "+233 ### ### ###", "country": "Ghana", "flag": "🇬🇭"},
    {"code": "+235 ## ## ## ##", "country": "Chad", "flag": "🇹🇩"},
    {"code": "+240 ## ### ####", "country": "Equatorial Guinea", "flag": "🇬🇶"},
    {"code": "+242 ## ### ####", "country": "Republic of the Congo", "flag": "🇨🇬"},
    {"code": "+243 ### ### ###", "country": "Democratic Republic of the Congo", "flag": "🇨🇩"},
    {"code": "+244 ### ### ###", "country": "Angola", "flag": "🇦🇴"},
    {"code": "+249 ## ### ####", "country": "Sudan", "flag": "🇸🇩"},
    {"code": "+250 ### ### ###", "country": "Rwanda", "flag": "🇷🇼"},
    {"code": "+251 ## ### ####", "country": "Ethiopia", "flag": "🇪🇹"},
    {"code": "+253 ## ## ## ##", "country": "Djibouti", "flag": "🇩🇯"},
    {"code": "+255 ## ### ####", "country": "Tanzania", "flag": "🇹🇿"},
    {"code": "+256 ### ### ###", "country": "Uganda", "flag": "🇺🇬"},
    {"code": "+260 ## ### ####", "country": "Zambia", "flag": "🇿🇲"},
    {"code": "+261 ## ## #####", "country": "Madagascar", "flag": "🇲🇬"},
    {"code": "+264 ## ### ####", "country": "Namibia", "flag": "🇳🇦"},
    {"code": "+265 # #### ####", "country": "Malawi", "flag": "🇲🇼"},
    {"code": "+30 ### ### ####", "country": "Greece", "flag": "🇬🇷"},
    {"code": "+351 ## ### ####", "country": "Portugal", "flag": "🇵🇹"},
    {"code": "+352 ### ### ###", "country": "Luxembourg", "flag": "🇱🇺"},
    {"code": "+353 ### ### ###", "country": "Ireland", "flag": "🇮🇪"},
    {"code": "+355 ### ### ###", "country": "Albania", "flag": "🇦🇱"},
    {"code": "+359 ### ### ###", "country": "Bulgaria", "flag": "🇧🇬"},
    {"code": "+377 ### ### ###", "country": "Monaco", "flag": "🇲🇨"},
    {"code": "+378 #### ######", "country": "San Marino", "flag": "🇸🇲"},
    {"code": "+381 ## ### ####", "country": "Serbia", "flag": "🇷🇸"},
    {"code": "+39 ### #### ###", "country": "Italy", "flag": "🇮🇹"},
    {"code": "+420 ### ### ###", "country": "Czech Republic", "flag": "🇨🇿"},
    {"code": "+421 ### ### ###", "country": "Slovakia", "flag": "🇸🇰"},
    {"code": "+43 ### ### ####", "country": "Austria", "flag": "🇦🇹"},
    {"code": "+44 ## #### ####", "country": "United Kingdom", "flag": "🇬🇧"},
    {"code": "+49 ### ### ####", "country": "Germany", "flag": "🇩🇪"},
    {"code": "+52 ### ### ####", "country": "Mexico", "flag": "🇲🇽"},
    {"code": "+54 ### ### ####", "country": "Argentina", "flag": "🇦🇷"},
    {"code": "+55 ## #### ####", "country": "Brazil", "flag": "🇧🇷"},
    {"code": "+55 ## 7### ####", "country": "Brazil", "flag": "🇧🇷"},
    {"code": "+57 ### ### ####", "country": "Colombia", "flag": "🇨🇴"},
    {"code": "+58 ### ### ####", "country": "Venezuela", "flag": "🇻🇪"},
    {"code": "+590 ### ### ###", "country": "Guadeloupe", "flag": "🇬🇵"},
    {"code": "+593 ## ### ####", "country": "Ecuador", "flag": "🇪🇨"},
    {"code": "+595 ### ### ###", "country": "Paraguay", "flag": "🇵🇾"},
    {"code": "+598 # ### ## ##", "country": "Uruguay", "flag": "🇺🇾"},
    {"code": "+62 8## ### ####", "country": "Indonesia", "flag": "🇮🇩"},
    {"code": "+63 ### ### ####", "country": "Philippines", "flag": "🇵🇭"},
    {"code": "+64 ### ### ####", "country": "New Zealand", "flag": "🇳🇿"},
    {"code": "+7 9## ### ## ##", "country": "Russia", "flag": "🇷🇺"},
    {"code": "+7 6## ### ## ##", "country": "Kazakhstan", "flag": "🇰🇿"},
    {"code": "+7 7## ### ## ##", "country": "Kazakhstan", "flag": "🇰🇿"},
    {"code": "+81 ## #### ####", "country": "Japan", "flag": "🇯🇵"},
    {"code": "+84 ### #### ###", "country": "Vietnam", "flag": "🇻🇳"},
    {"code": "+86 ### #### ###", "country": "China", "flag": "🇨🇳"},
    {"code": "+886 # #### ####", "country": "Taiwan", "flag": "🇹🇼"},
    {"code": "+90 ### ### ####", "country": "Turkey", "flag": "🇹🇷"},
    {"code": "+91 #### ### ###", "country": "India", "flag": "🇮🇳"},
    {"code": "+92 ### ### ####", "country": "Pakistan", "flag": "🇵🇰"},
    {"code": "+962 # #### ####", "country": "Jordan", "flag": "🇯🇴"},
    {"code": "+963 ## #### ###", "country": "Syria", "flag": "🇸🇾"},
    {"code": "+966 5 #### ####", "country": "Saudi Arabia", "flag": "🇸🇦"},
    {"code": "+967 ### ### ###", "country": "Yemen", "flag": "🇾🇪"},
    {"code": "+970 ## ### ####", "country": "Palestine", "flag": "🇵🇸"},
    {"code": "+971 5# ### ####", "country": "United Arab Emirates", "flag": "🇦🇪"},
    {"code": "+972 5# ### ####", "country": "Israel", "flag": "🇮🇱"},
    {"code": "+98 ### ### ####", "country": "Iran", "flag": "🇮🇷"},
    {"code": "+992 ## ### ####", "country": "Tajikistan", "flag": "🇹🇯"},
    {"code": "+995 ### ### ###", "country": "Georgia", "flag": "🇬🇪"},
    {"code": "+996 ### ### ###", "country": "Kyrgyzstan", "flag": "🇰🇬"},
    {"code": "+998 ## ### ####", "country": "Uzbekistan", "flag": "🇺🇿"},
    {"code": "+234 ### ### ####", "country": "Nigeria", "flag": "🇳🇬"},
    {"code": "+234 ### ### ####", "country": "Nigeria", "flag": "🇳🇬"},
    {"code": "+375 ## ### ## ##", "country": "Belarus", "flag": "🇧🇾"},
    {"code": "+380 ## ### ## ##", "country": "Ukraine", "flag": "🇺🇦"},
    {"code": "+423 ### ### ####", "country": "Liechtenstein", "flag": "🇱🇮"},
    {"code": "+49 #### ### ####", "country": "Germany", "flag": "🇩🇪"},
    {"code": "+55 ## 9#### ####", "country": "Brazil", "flag": "🇧🇷"},
    {"code": "+596 ### ## ## ##", "country": "Martinique", "flag": "🇲🇶"},
    {"code": "+850 ### #### ###", "country": "North Korea", "flag": "🇰🇵"},
    {"code": "+850 191 ### ####", "country": "North Korea", "flag": "🇰🇵"},
    {"code": "+856 20## ### ###", "country": "Laos", "flag": "🇱🇦"},
    {"code": "+86 ### #### ####", "country": "China", "flag": "🇨🇳"},
    {"code": "+964 ### ### ####", "country": "Iraq", "flag": "🇮🇶"},
    {"code": "+994 ## ### ## ##", "country": "Azerbaijan", "flag": "🇦🇿"},
    {"code": "+358 ### ### ## ##", "country": "Finland", "flag": "🇫🇮"},
    {"code": "+62 8## ### ## ###", "country": "Indonesia", "flag": "🇮🇩"},
    {"code": "+86 ## ##### #####", "country": "China", "flag": "🇨🇳"},
    {"code": "+850 #### #############", "country": "North Korea", "flag": "🇰🇵"}
  ];

  // Определяем маску по коду
  maskList.forEach(item => {
    let code = item.code.replace(/[\s#]/g, '');
    if (val.startsWith(code.replace('+', ''))) {
      matrix = item.code;
      if (flagEl) {
        flagEl.textContent = item.flag;
      }
    }
  });

  let i = 0;
  return matrix.replace(/(?!\+)./g, function (a) {
    return /[#\d]/.test(a) && i < val.length ? val.charAt(i++) : i >= val.length ? '' : a;
  });
}

// следим за изменением от родителя
watch(
    () => props.modelValue,
    (newValue: string) => {
      const formatted = formatPhone(String(newValue));
      if (formatted) {
        value.value = formatted;
      }
    }
)

// НОВЫЙ watch для локального значения - форматирует при вводе
watch(
    () => value.value,
    (newValue) => {
      const formatted = formatPhone(String(newValue));
      if (formatted && formatted !== newValue) {
        value.value = formatted;
      }
    }
)

const handleInput = () => {
  emit("update:modelValue", value.value)
}

</script>

<template>
  <div>
    <label :for="props.id"
           class="block text-sm/6 font-semibold">
      {{ props.label }} <span class="text-red-600">{{ props.required ? '*' : '' }}</span></label>
    <div class="mt-1 relative">
      <span class="phone-flag absolute mt-1 phone-flag right-3"></span>
      <input :id="props.id" :required="props.required" @input="handleInput" v-model="value" type="text"
             :name="props.name" autocomplete=""
             :class="[props.required ? 'border-red-200' :'border-gray-300 ']"
             class="block w-full px-3 py-2 border rounded-md shadow-sm focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm"/>
    </div>
  </div>
</template>

<style scoped lang="scss">

</style>