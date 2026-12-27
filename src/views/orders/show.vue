<template>
    <b-container fluid class="py-4" v-if="checkPermission(['order_view'])">
        <b-row>
            <!-- ستون جزئیات سفارش -->
            <b-col cols="12" lg="4">
                <b-card header="جزئیات سفارش" class="mb-3">
                    <ul class="list-unstyled mb-0">
                        <li><strong>مشتری:</strong> {{ order.user?.full_name }}</li>
                        <template v-if="order.address">
                            <li><strong>گیرنده:</strong> {{ order.address.receiver_name }}</li>
                            <li><strong>آدرس:</strong> {{
                                order.address.province.name + " - " + order.address.city.name + " - "
                                + order.address.address_line
                            }}</li>
                            <li><strong>کدپستی:</strong> {{ order.address.postal_code }}</li>
                            <li><strong>شماره تماس گیرنده:</strong> {{ order.address.phone }}</li>
                        </template>
                        <li><strong>روش حمل:</strong> {{ order.shipping?.title }}</li>
                        <li><strong>روش پرداخت:</strong> {{ paymentMethods[order.payment_method] }}</li>
                        <li v-if="order.payment_method == 'card_transfer'"><strong>وضعیت رسید:</strong>
                            {{ order.card_transfer_receipt?.status == "approved" ?
                                "تایید شده" : order.card_transfer_receipt?.status == "rejected" ? "رد شده" : "در حال بررسی"
                            }}
                        </li>
                    </ul>
                </b-card>
            </b-col>
            <!-- ستون خلاصه سفارش -->
            <b-col cols="12" lg="4">
                <b-card header="خلاصه سفارش">
                    <ul class="list-unstyled mb-0">
                        <li><strong>تعداد اقلام سفارش:</strong> {{ order.items ? allQunatity : "-" }} عدد</li>
                        <li><strong>جمع جزء:</strong> {{ formatPrice(order.subtotal) }}</li>
                        <li><strong>تخفیف محصول:</strong> {{ formatPrice(order.discount_amount) }}</li>
                        <li><strong>تخفیف باشگاه مشتریان:</strong> {{ formatPrice(order.club_volume_discount) }}</li>
                        <li><strong>هزینه ارسال:</strong> {{ formatPrice(order.shipping_cost) }}</li>
                        <li v-if="order.packaging_cost"><strong>هزینه بسته بندی:</strong> {{ formatPrice(order.packaging_cost) }}</li>
                        
                        <li class="mt-2">
                            <strong class="h5">جمع کل:</strong>
                            <span class="h5">{{ formatPrice(order.total) }}</span>
                        </li>
                    </ul>
                </b-card>
            </b-col>
            <b-col cols="12" lg="4">
                <b-card header="وضعیت‌ها" class="mb-3">
                    <b-form-group label="وضعیت سفارش" label-for="order-status">
                        <b-form-select id="order-status" v-model="order.status" :options="orderStatusOptions" />
                    </b-form-group>

                    <b-form-group label="وضعیت پرداخت" label-for="payment-status">
                        <b-form-select id="payment-status" disabled v-model="order.payment_status"
                            :options="paymentStatusOptions" />
                    </b-form-group>

                    <b-button variant="primary" block class="mt-3" @click="updateOrder">
                        ذخیره تغییرات
                    </b-button>
                </b-card>
            </b-col>
        </b-row>

        <!-- ═══════════ بخش آنی‌پو ═══════════ -->
        <b-row>
            <b-col cols="12">
                <b-card header="اطلاعات آنی‌پو" class="mb-3">
                    <template v-if="order.anipo_order">
                        <ul class="list-unstyled mb-3">
                            <li>
                                <strong>کد سفارش در آنی‌پو:</strong>
                                <span class="text-monospace">{{ order.anipo_order.anipo_order_code }}</span>
                            </li>
                            <li>
                                <strong>وضعیت همگام‌سازی:</strong>
                                <b-badge :variant="syncStatusVariant(order.anipo_order.sync_status)">
                                    {{ syncStatusLabel(order.anipo_order.sync_status) }}
                                </b-badge>
                            </li>
                            <li>
                                <strong>وضعیت در آنی‌پو:</strong>
                                {{ order.anipo_order.anipo_status || "—" }}
                            </li>
                            <li>
                                <strong>کد رهگیری پستی:</strong>
                                <template v-if="order.anipo_order.anipo_barcode">
                                    <span class="text-monospace font-weight-bold">
                                        {{ order.anipo_order.anipo_barcode }}
                                    </span>
                                    <b-button size="sm" variant="outline-secondary" class="ms-2" @click="copyBarcode">
                                        کپی
                                    </b-button>
                                </template>
                                <span v-else class="text-muted">هنوز صادر نشده</span>
                            </li>
                            <li v-if="order.anipo_order.barcode_issued_at">
                                <strong>زمان صدور بارکد:</strong>
                                {{ formatDate(order.anipo_order.barcode_issued_at) }}
                            </li>
                            <li v-if="order.anipo_order.synced_at">
                                <strong>زمان ارسال به آنی‌پو:</strong>
                                {{ formatDate(order.anipo_order.synced_at) }}
                            </li>
                            <li v-if="order.anipo_order.last_error">
                                <strong class="text-danger">آخرین خطا:</strong>
                                <span class="text-danger">{{ order.anipo_order.last_error }}</span>
                            </li>
                        </ul>

                        <b-button variant="info" :disabled="refreshing" @click="refreshAnipo">
                            <b-spinner v-if="refreshing" small class="me-2"></b-spinner>
                            {{ refreshing ? "در حال بررسی..." : "بروزرسانی وضعیت از آنی‌پو" }}
                        </b-button>
                    </template>

                    <template v-else>
                        <p class="text-muted mb-3">
                            این سفارش هنوز به آنی‌پو ارسال نشده است.
                        </p>
                        <b-button variant="success" :disabled="sending" @click="sendToAnipo">
                            <b-spinner v-if="sending" small class="me-2"></b-spinner>
                            {{ sending ? "در حال ارسال..." : "ارسال به آنی‌پو" }}
                        </b-button>
                    </template>
                </b-card>
            </b-col>
        </b-row>

        <b-row>
            <!-- ستون آیتم‌های سفارش -->
            <b-col cols="12" lg="12">
                <b-card header="آیتم‌های سفارش">
                    <div class="card-body table-responsive">
                        <table class="table table-bordered align-middle text-center">
                            <thead>
                                <tr>
                                    <th>#</th>
                                    <th>محصول</th>
                                    <th>تصویر</th>
                                    <th>تعداد</th>
                                    <th>قیمت واحد(تومان)</th>
                                    <th>مجموع(تومان)</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr v-for="(item, index) in order.items" :key="item.id">
                                    <td>{{ index + 1 }}</td>
                                    <td>{{ getProductTitle(item) }}</td>
                                    <td>{{ getProductImage(item) }}</td>
                                    <td>{{ item.quantity }}</td>
                                    <td>{{ item.price.toLocaleString() }}</td>
                                    <td>{{ Number(item.quantity * item.price).toLocaleString() }}</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </b-card>
            </b-col>
        </b-row>
    </b-container>
</template>

<script setup>
import { ref, onMounted, computed } from "vue"
import axios from "axios"
import { toast } from "vue3-toastify"
import "vue3-toastify/dist/index.css"
import { useRoute } from "vue-router"

import { useAdmin } from '@/stores/modules/admin';
const store = useAdmin();
const checkPermission = store.checkPermission;
const route = useRoute();
const order = ref({ items: [] })

const sending = ref(false)
const refreshing = ref(false)

const orderStatusOptions = [
    { value: "pending", text: "در انتظار" },
    { value: "reserved", text: "رزرو شده" },
    { value: "processing", text: "در حال پردازش" },
    { value: "shipped", text: "ارسال شده" },
    { value: "paid", text: "پرداخت شده" },
    { value: "completed", text: "تکمیل شده" },
    { value: "canceled", text: "لغو شده" },
    { value: "returned", text: "مرجوع شده" },
]

const paymentMethods = {
    online: "پرداخت آنلاین",
    wallet: "کیف پول",
    cod: "پرداخت در محل",
    card_transfer: "کارت به کارت",
}

const paymentStatusOptions = [
    { value: "pending", text: "در انتظار پرداخت" },
    { value: "paid", text: "پرداخت شده" },
    { value: "failed", text: "ناموفق" },
    { value: "refunded", text: "برگشت داده شده" },
]

const syncStatusLabels = {
    pending: "در انتظار ارسال",
    syncing: "در حال ارسال",
    synced: "ارسال شده",
    failed: "ناموفق",
    barcode_issued: "بارکد صادر شده",
    cancelled: "لغو شده",
}

const fetchOrder = async () => {
    try {
        const { data } = await axios.get(`/orders/${route.params.id}`)
        order.value = data.data
    } catch (e) {
        toast.error("خطا در گرفتن اطلاعات سفارش")
    }
}

const allQunatity = computed(() => {
    return order.value.items.reduce((a, b) => a + b.quantity, 0)
})

const updateOrder = async () => {
    try {
        let fd = new FormData();
        fd.append("status", order.value.status)
        await axios.post(`/orders-change-status/${order.value.id}`, fd)
        toast.success("سفارش با موفقیت بروزرسانی شد")
    } catch (e) {
        toast.error("خطا در بروزرسانی سفارش")
    }
}

// ─── آنی‌پو ───

const sendToAnipo = async () => {
    sending.value = true
    try {
        const { data } = await axios.post(`/anipo/orders/send`, {
            order_ids: [order.value.id]
        })

        if (data.success) {
            toast.success(data.message || "سفارش به آنی‌پو ارسال شد")
        } else {
            toast.error(data.failed?.[0]?.message || "خطا در ارسال به آنی‌پو")
        }

        await fetchOrder()
    } catch (e) {
        toast.error(e.response?.data?.message || "خطا در ارسال به آنی‌پو")
    } finally {
        sending.value = false
    }
}

const refreshAnipo = async () => {
    refreshing.value = true
    try {
        const { data } = await axios.post(`/anipo/orders/${order.value.id}/refresh`)

        if (data.success) {
            if (data.issued && data.barcode) {
                toast.success(`بارکد صادر شد: ${data.barcode}`)
            } else {
                toast.info(data.message || "بارکد هنوز صادر نشده است")
            }
        } else {
            toast.warning(data.message || "بروزرسانی انجام نشد")
        }

        await fetchOrder()
    } catch (e) {
        toast.error(e.response?.data?.message || "خطا در بروزرسانی وضعیت")
    } finally {
        refreshing.value = false
    }
}

const copyBarcode = async () => {
    try {
        await navigator.clipboard.writeText(order.value.anipo_order.anipo_barcode)
        toast.success("کد رهگیری کپی شد")
    } catch {
        toast.error("کپی انجام نشد")
    }
}

const syncStatusLabel = (status) => syncStatusLabels[status] || status

const syncStatusVariant = (status) => {
    return {
        pending: "secondary",
        syncing: "info",
        synced: "primary",
        failed: "danger",
        barcode_issued: "success",
        cancelled: "dark",
    }[status] || "secondary"
}

const formatDate = (val) => {
    if (!val) return "—"
    return new Date(val).toLocaleString("fa-IR")
}

onMounted(fetchOrder)

function getProductTitle(item) {
    let title = item.product.title;
    if (item.variant && item.variant.values.length) {
        title += ` [${item.variant.values.map(att => att.value).join("-")}]`
    }
    return title;
}

function getProductImage(item) {
    if (!item.main_image) return ""
    return baseImageAddress + item.main_image
}

const formatPrice = (val) => {
    if (!val) return "0"
    return new Intl.NumberFormat("fa-IR").format(val) + " تومان"
}
</script>

<style scoped>
ul li {
    margin-bottom: 0.5rem;
}
</style>