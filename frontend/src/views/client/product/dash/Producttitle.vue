<script setup>
import { productClient } from '@/constant'
const fetchGetListProduct = async (category="", page=1, per_page=30) => {
    const result =await store.dispatch('client/product/' + productClient.get_list_product_by_type, {category, page, per_page})
}
const chooseCategory = (code, index) => {
    active_menu.value = index
    store.commit('client/product/CHANGE_CATEGORY', code)
    fetchGetListProduct(category.value, 1, 30)
}
const isVisible = ref(false);
var active_menu = ref(0);
const store = useStore();
const categories = computed(() => store.getters['client/product/get_categories'] );
const category = computed(() => store.state.client.product.category)
onMounted(() => {
  setTimeout(() => {
    isVisible.value = true;
  }, 500);
  console.log("category", categories.value);
});

</script>

<template>
    <div class="col-span-12 animate-push-top-bot mt-7 max-md:pb-5">
    <!-- Tiêu đề -->
        <div class="text-2xl sm:text-3xl md:text-4xl font-semibold font-serif text-center">
            <span class="inline border-b-4 border-[var(--maincolor)] dark:border-blue-500 pb-2 dark:text-white">
            Featured Product
            </span>
        </div>

    <!-- Menu danh mục -->
        <div class="mt-8 overflow-x-auto">
            <ul
            class="flex flex-wrap   justify-center md:flex-nowrap md:justify-center md:gap-8  md:px-0 items-center gap-4  px-2  min-w-max md:min-w-0"
            >
            <li
                v-for="(category, index) in categories"
                :key="index"
                class="text-base sm:text-lg sm:px-6 pb-1 px-4  text-slate-800 dark:text-gray-300 cursor-pointer relative before:absolute before:bottom-0 before:left-0 before:w-full before:bg-[var(--maincolor)] dark:before:bg-blue-500 before:scale-x-0 before:origin-left before:transition-transform before:duration-500 whitespace-nowrap"
                :class="active_menu == index 
                ? 'border-[var(--maincolor)] border-b-4 dark:border-blue-500' 
                : 'hover:before:scale-x-100 before:h-1'"
                @click="chooseCategory(category.id, index)"
            >
                {{ category.name }}
            </li>
            </ul>
        </div>
    </div>

</template>
