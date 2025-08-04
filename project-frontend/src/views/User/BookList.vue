<template>
    <div>
        <h4><i class="fa-solid fa-book-open"></i> Danh sách sách</h4>

        <!-- Tìm kiếm -->
        <InputSearch v-model="searchText" @submit="timKiemSach" />

        <!-- Danh sách sách -->
        <div class="row">
            <div v-for="book in books" :key="book.MaSach" class="col-md-4 mb-3">
                <div class="card h-100">
                    <div class="card-body">
                        <h5 class="card-title">{{ book.TenSach }}</h5>
                        <p class="card-text">
                            Tác giả: {{ book.NguonGoc }}<br />
                            Năm xuất bản: {{ book.NamXuatBan }}<br />
                            Số lượng: {{ book.SoQuyen }}
                        </p>
                        <button class="btn btn-primary w-100" @click="muonSach(book.MaSach)"
                            :disabled="book.SoQuyen <= 0">
                            Mượn sách
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<script>
import InputSearch from "@/components/InputSearch.vue";
import SachService from "@/services/sach.service";
import MuonSachService from "@/services/muonsach.service";

export default {
    components: { InputSearch },
    data() {
        return {
            searchText: "",
            allBooks: [],
            books: [],
        };
    },
    async mounted() {
        await this.fetchBooks();
    },
    methods: {
        async fetchBooks() {
            try {
                const data = await SachService.getAll();
                this.allBooks = data;
                this.books = data;
            } catch (err) {
                console.error("Lỗi khi tải sách:", err);
            }
        },

        timKiemSach() {
            const tuKhoa = this.searchText.trim().toLowerCase();
            if (!tuKhoa) {
                this.books = this.allBooks;
                return;
            }

            this.books = this.allBooks.filter(
                (b) =>
                    b.TenSach?.toLowerCase().includes(tuKhoa) ||
                    b.NguonGoc?.toLowerCase().includes(tuKhoa)
            );
        },

        async muonSach(maSach) {
            const docGia = JSON.parse(localStorage.getItem("user"));
            if (!docGia || !docGia.user?.MaDocGia) {
                alert("Bạn cần đăng nhập để mượn sách.");
                return;
            }

            const maDocGia = docGia.user.MaDocGia;

            try {
                const danhSachPhieu = await MuonSachService.findByMaDocGia(maDocGia);

                const daMuon = danhSachPhieu.find(
                    (p) => p.MaSach === maSach && p.TrangThai !== "Đã trả"
                );

                if (daMuon) {
                    if (daMuon.TrangThai === "Chờ duyệt") {
                        alert("Bạn đã đăng ký mượn sách này và đang chờ duyệt.");
                    } else if (["Đã mượn", "Đã duyệt"].includes(daMuon.TrangThai)) {
                        alert("Bạn đang mượn sách này.");
                    }
                    return;
                }

                await MuonSachService.create({
                    MaDocGia: maDocGia,
                    MaSach: maSach,
                    TrangThai: "Chờ duyệt",
                    NgayMuon: "",
                    NgayTra: "",
                    NgayTraThuc: "",
                    TienPhatTreHan: 0,
                });

                alert("✅ Đăng ký mượn thành công. Vui lòng chờ duyệt!");
            } catch (err) {
                console.error(err);
                alert("Không thể đăng ký mượn sách.");
            }
        },
    },
};
</script>
