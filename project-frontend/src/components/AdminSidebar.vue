<template>
    <div class="col-2 bg-danger text-white p-3 d-flex flex-column justify-content-between"
        style="position: fixed; left: 0; top: 0; height: 100vh; width: 16.666%;">
        <div>
            <div class="text-center">
                <img :src="logo" class="img-fluid w-75 mt-3" alt="Logo">
                <p class="fs-4 mt-3">Hello, admin</p>
            </div>
            <ul class="list-unstyled fs-5 mx-3">
                <li class="hover-admin">
                    <router-link to="/admin/nhanvien" class="text-decoration-none text-white d-block py-2">Nhân
                        viên <i class="fa-solid fa-user-tie"></i></router-link>
                </li>
                <li class="hover-admin">
                    <router-link to="/admin/docgia" class="text-decoration-none text-white d-block py-2">Độc
                        giả <i class="fa-solid fa-user"></i></router-link>
                </li>
                <li class="hover-admin">
                    <router-link to="/admin/sach" class="text-decoration-none text-white d-block py-2">Sách <i
                            class="fa-solid fa-book-open"></i></router-link>
                </li>
                <li class="hover-admin">
                    <router-link to="/admin/nhaxuatban" class="text-decoration-none text-white d-block py-2">NXB <i
                            class="fa-solid fa-newspaper"></i></router-link>
                </li>
                <li class="hover-admin">
                    <router-link to="/admin/muon" class="text-decoration-none text-white d-block py-2">Phiếu
                        Mượn <i class="fa-solid fa-file-signature"></i></router-link>
                </li>
                <li class="hover-admin">
                    <router-link to="/admin/trasach" class="text-decoration-none text-white d-block py-2">Trả
                        Sách <i class="fa-solid fa-arrow-rotate-left"></i></router-link>
                </li>
            </ul>
        </div>

        <!-- Nút Đăng xuất -->
        <div class="text-center mb-3">
            <button @click="logout" class="btn btn-outline-light w-100">Đăng xuất</button>
        </div>

    </div>
</template>

<script>
import logo from "@/assets/logo.png";

export default {
    data() {
        return { logo };
    },
    methods: {
        logout() {
            const confirmLogout = window.confirm("Bạn có chắc chắn muốn đăng xuất?");
            if (confirmLogout) {
                localStorage.removeItem("user");
                this.$router.push("/login");
            }
        },
    },
};
</script>

<style>
.hover-admin:hover {
    background-color: #c82333;
    border-radius: 5px;
    padding-left: 5px;
}
</style>
