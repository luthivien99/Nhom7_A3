
#include <iostream>
#include <string>
#include <vector>
#include <iomanip>
using namespace std;

// ============================================
// LOP HOP DONG BAO HIEM
// Du lieu mo phong do TV1 va TV2 cung cap
// ============================================

class HopDongBaoHiem {
private:
    string maHopDong;
    string ngayBatDau;
    string ngayKetThuc;
    vector<string> phamViBaoHiem;
    double hanMucConLai;
    double mucBoiThuongToiDa;

public:
    HopDongBaoHiem() {
        maHopDong = "";
        ngayBatDau = "";
        ngayKetThuc = "";
        hanMucConLai = 0;
        mucBoiThuongToiDa = 0;
    }

    HopDongBaoHiem(string ma, string batDau,
                   string ketThuc, double hanMuc,
                   double mucToiDa) {
        maHopDong = ma;
        ngayBatDau = batDau;
        ngayKetThuc = ketThuc;
        hanMucConLai = hanMuc;
        mucBoiThuongToiDa = mucToiDa;
    }

    void themPhamViBaoHiem(string loai) {
        phamViBaoHiem.push_back(loai);
    }

    string getMaHopDong() const {
        return maHopDong;
    }

    string getNgayBatDau() const {
        return ngayBatDau;
    }

    string getNgayKetThuc() const {
        return ngayKetThuc;
    }

    double getHanMucConLai() const {
        return hanMucConLai;
    }

    double getMucBoiThuongToiDa() const {
        return mucBoiThuongToiDa;
    }

    void capNhatHanMuc(double soTien) {
        hanMucConLai -= soTien;
    }

    bool kiemTraPhamVi(string loaiSuKien) const {
        int i;

        for (i = 0; i < (int)phamViBaoHiem.size(); i++) {
            if (phamViBaoHiem[i] == loaiSuKien) {
                return true;
            }
        }

        return false;
    }
};


// ============================================
// LOP YEU CAU BOI THUONG - TV4
// ============================================

class YeuCauBoiThuong {
private:
    string maYeuCau;
    string maHopDong;
    string ngayXayRaSuKien;
    string loaiSuKien;
    string moTaSuKien;

    double soTienYeuCauBoiThuong;
    double soTienDuocBoiThuong;

    string trangThai;
    string lyDo;

public:

    // Ham khoi tao
    YeuCauBoiThuong() {
        maYeuCau = "";
        maHopDong = "";
        ngayXayRaSuKien = "";
        loaiSuKien = "";
        moTaSuKien = "";

        soTienYeuCauBoiThuong = 0;
        soTienDuocBoiThuong = 0;

        trangThai = "Cho xet duyet";
        lyDo = "";
    }

    // Lay ma yeu cau
    string getMaYeuCau() const {
        return maYeuCau;
    }

    // Lay ma hop dong
    string getMaHopDong() const {
        return maHopDong;
    }

    // Lay trang thai
    string getTrangThai() const {
        return trangThai;
    }


    // ========================================
    // KIEM TRA NGAY HOP LE
    // Dinh dang YYYYMMDD
    // Khong dung stoi() hoac atoi()
    // ========================================

    bool kiemTraNgay(string ngay) const {

        if (ngay.length() != 8) {
            return false;
        }

        int i;

        // Kiem tra ky tu phai la chu so
        for (i = 0; i < 8; i++) {
            if (ngay[i] < '0' || ngay[i] > '9') {
                return false;
            }
        }

        int nam = 0;
        int thang = 0;
        int ngayThang = 0;

        // Chuyen 4 ky tu dau thanh nam
        for (i = 0; i < 4; i++) {
            nam = nam * 10 + (ngay[i] - '0');
        }

        // Chuyen 2 ky tu tiep theo thanh thang
        for (i = 4; i < 6; i++) {
            thang = thang * 10 + (ngay[i] - '0');
        }

        // Chuyen 2 ky tu cuoi thanh ngay
        for (i = 6; i < 8; i++) {
            ngayThang = ngayThang * 10 + (ngay[i] - '0');
        }

        if (nam < 1 || thang < 1 || thang > 12) {
            return false;
        }

        int soNgay[12] = {
            31, 28, 31, 30, 31, 30,
            31, 31, 30, 31, 30, 31
        };

        // Kiem tra nam nhuan
        bool namNhuan = (nam % 400 == 0) ||
                        (nam % 4 == 0 && nam % 100 != 0);

        if (namNhuan) {
            soNgay[1] = 29;
        }

        if (ngayThang < 1 ||
            ngayThang > soNgay[thang - 1]) {
            return false;
        }

        return true;
    }


    // ========================================
    // TIM HOP DONG THEO MA
    // ========================================

    int timHopDong(
        const vector<HopDongBaoHiem>& dsHopDong,
        string ma
    ) const {

        int i;

        for (i = 0; i < (int)dsHopDong.size(); i++) {
            if (dsHopDong[i].getMaHopDong() == ma) {
                return i;
            }
        }

        return -1;
    }


    // ========================================
    // KIEM TRA MA YEU CAU TRUNG
    // ========================================

    bool kiemTraMaTrung(
        const vector<YeuCauBoiThuong>& dsYeuCau
    ) const {

        int i;

        for (i = 0; i < (int)dsYeuCau.size(); i++) {
            if (dsYeuCau[i].getMaYeuCau() == maYeuCau) {
                return true;
            }
        }

        return false;
    }


    // ========================================
    // 4. NOP YEU CAU BOI THUONG
    // ========================================

    void nopYeuCauBoiThuong(
        vector<YeuCauBoiThuong>& dsYeuCau,
        const vector<HopDongBaoHiem>& dsHopDong
    ) {

        cout << "\n========== 4. NOP YEU CAU BOI THUONG ==========\n";

        // Nhap ma yeu cau
        cout << "Ma yeu cau: ";
        getline(cin, maYeuCau);

        // Kiem tra ma yeu cau
        if (maYeuCau == "" || kiemTraMaTrung(dsYeuCau)) {
            cout << "Ma yeu cau khong hop le hoac bi trung!\n";
            return;
        }

        // Nhap ma hop dong
        cout << "Ma hop dong: ";
        getline(cin, maHopDong);

        // Kiem tra ma hop dong
        int viTri = timHopDong(dsHopDong, maHopDong);

        if (viTri == -1) {
            cout << "Khong tim thay ma hop dong!\n";
            return;
        }

        // Nhap ngay xay ra su kien
        cout << "Ngay xay ra su kien (YYYYMMDD): ";
        getline(cin, ngayXayRaSuKien);

        if (!kiemTraNgay(ngayXayRaSuKien)) {
            cout << "Ngay xay ra su kien khong hop le!\n";
            return;
        }

        // Nhap loai su kien
        cout << "Loai su kien: ";
        getline(cin, loaiSuKien);

        if (loaiSuKien == "") {
            cout << "Loai su kien khong duoc de trong!\n";
            return;
        }

        // Nhap mo ta su kien
        cout << "Mo ta su kien: ";
        getline(cin, moTaSuKien);

        if (moTaSuKien == "") {
            cout << "Mo ta su kien khong duoc de trong!\n";
            return;
        }

        // Nhap so tien yeu cau
        cout << "So tien yeu cau boi thuong: ";

        if (!(cin >> soTienYeuCauBoiThuong)) {
            cout << "So tien khong hop le!\n";
            cin.clear();
            cin.ignore(10000, '\n');
            return;
        }

        cin.ignore(10000, '\n');

        if (soTienYeuCauBoiThuong <= 0) {
            cout << "So tien phai lon hon 0!\n";
            return;
        }

        // Khoi tao trang thai
        soTienDuocBoiThuong = 0;
        trangThai = "Cho xet duyet";
        lyDo = "";

        // Luu vao danh sach
        dsYeuCau.push_back(*this);

        cout << "\nNop yeu cau thanh cong!\n";
        cout << "Trang thai: Cho xet duyet\n";
    }


    // ========================================
    // 5.1 HIEN THI YEU CAU CHO XET DUYET
    // ========================================

    static void hienThiYeuCauChoXetDuyet(
        const vector<YeuCauBoiThuong>& dsYeuCau
    ) {

        cout << "\n========== DANH SACH YEU CAU CHO XET DUYET ==========\n";

        bool coYeuCau = false;

        int i;

        for (i = 0; i < (int)dsYeuCau.size(); i++) {

            if (dsYeuCau[i].trangThai == "Cho xet duyet") {
                dsYeuCau[i].hienThi();
                coYeuCau = true;
            }
        }

        if (!coYeuCau) {
            cout << "Khong co yeu cau nao dang cho xet duyet!\n";
        }
    }


    // ========================================
    // 5.2 XET DUYET YEU CAU BOI THUONG
    // ========================================

    void xetDuyet(
        vector<HopDongBaoHiem>& dsHopDong
    ) {

        cout << "\n========== XET DUYET YEU CAU ==========\n";

        // Kiem tra trang thai
        if (trangThai != "Cho xet duyet") {
            cout << "Yeu cau khong o trang thai cho xet duyet!\n";
            return;
        }

        // Buoc 1: Kiem tra hop dong ton tai
        int viTri = timHopDong(dsHopDong, maHopDong);

        if (viTri == -1) {
            trangThai = "Tu choi";
            lyDo = "Khong ton tai hop dong";
            return;
        }

        HopDongBaoHiem& hd = dsHopDong[viTri];

        // Buoc 2: Kiem tra hieu luc hop dong
        if (ngayXayRaSuKien < hd.getNgayBatDau() ||
            ngayXayRaSuKien > hd.getNgayKetThuc()) {

            trangThai = "Tu choi";
            lyDo = "Hop dong khong con hieu luc";
            return;
        }

        // Buoc 3: Kiem tra pham vi bao hiem
        if (!hd.kiemTraPhamVi(loaiSuKien)) {
            trangThai = "Tu choi";
            lyDo = "Su kien khong thuoc pham vi bao hiem";
            return;
        }

        // Buoc 4: Kiem tra han muc con lai
        if (hd.getHanMucConLai() <= 0) {
            trangThai = "Tu choi";
            lyDo = "Han muc boi thuong da het";
            return;
        }

        // Buoc 5: Tinh tien boi thuong
        tinhTienBoiThuong(hd);

        cout << "Da hoan thanh xet duyet!\n";
    }


    // ========================================
    // 5.3 TINH TIEN BOI THUONG
    // ========================================

    void tinhTienBoiThuong(HopDongBaoHiem& hd) {

        if (trangThai != "Cho xet duyet") {
            return;
        }

        double hanMuc = hd.getHanMucConLai();
        double mucToiDa = hd.getMucBoiThuongToiDa();

        if (mucToiDa <= 0) {
            trangThai = "Tu choi";
            lyDo = "Muc boi thuong khong hop le";
            return;
        }

        // Chon so tien nho nhat trong 3 gia tri
        soTienDuocBoiThuong = soTienYeuCauBoiThuong;

        if (hanMuc < soTienDuocBoiThuong) {
            soTienDuocBoiThuong = hanMuc;
        }

        if (mucToiDa < soTienDuocBoiThuong) {
            soTienDuocBoiThuong = mucToiDa;
        }

        if (soTienDuocBoiThuong <= 0) {
            trangThai = "Tu choi";
            lyDo = "Khong du dieu kien boi thuong";
            return;
        }

        // Cap nhat han muc
        hd.capNhatHanMuc(soTienDuocBoiThuong);

        // Cap nhat trang thai
        trangThai = "Da duyet";
        lyDo = "Yeu cau du dieu kien boi thuong";
    }


    // ========================================
    // HIEN THI THONG TIN YEU CAU
    // ========================================

    void hienThi() const {

        cout << "\n------------------------------------\n";

        cout << "Ma yeu cau: " << maYeuCau << endl;
        cout << "Ma hop dong: " << maHopDong << endl;
        cout << "Ngay xay ra su kien: " << ngayXayRaSuKien << endl;
        cout << "Loai su kien: " << loaiSuKien << endl;
        cout << "Mo ta su kien: " << moTaSuKien << endl;

        cout << fixed << setprecision(0);

        cout << "So tien yeu cau: "
             << soTienYeuCauBoiThuong << " VND\n";

        cout << "So tien duoc boi thuong: "
             << soTienDuocBoiThuong << " VND\n";

        cout << "Trang thai: " << trangThai << endl;
        cout << "Ket qua: " << lyDo << endl;

        cout << "------------------------------------\n";
    }

};


// ============================================
// 5. MENU XET DUYET YEU CAU BOI THUONG
// ============================================

void menuXetDuyet(
    vector<YeuCauBoiThuong>& dsYeuCau,
    vector<HopDongBaoHiem>& dsHopDong
) {

    int chon;

    do {

        cout << "\n========== 5. XET DUYET YEU CAU BOI THUONG ==========\n";
        cout << "1. Hien thi yeu cau cho xet duyet\n";
        cout << "2. Xet duyet yeu cau\n";
        cout << "3. Hien thi ket qua xet duyet\n";
        cout << "0. Quay lai menu chinh\n";

        cout << "Lua chon: ";

        if (!(cin >> chon)) {
            cin.clear();
            cin.ignore(10000, '\n');
            cout << "Lua chon khong hop le!\n";
            continue;
        }

        cin.ignore(10000, '\n');

        switch (chon) {

            case 1: {
                YeuCauBoiThuong::hienThiYeuCauChoXetDuyet(dsYeuCau);
                break;
            }

            case 2: {

                YeuCauBoiThuong::hienThiYeuCauChoXetDuyet(dsYeuCau);

                string ma;

                cout << "\nNhap ma yeu cau can xet duyet: ";
                getline(cin, ma);

                bool timThay = false;

                int i;

                for (i = 0; i < (int)dsYeuCau.size(); i++) {

                    if (dsYeuCau[i].getMaYeuCau() == ma) {

                        dsYeuCau[i].xetDuyet(dsHopDong);

                        dsYeuCau[i].hienThi();

                        timThay = true;

                        break;
                    }
                }

                if (!timThay) {
                    cout << "Khong tim thay ma yeu cau!\n";
                }

                break;
            }

            case 3: {

                cout << "\n========== KET QUA XET DUYET ==========\n";

                int i;

                for (i = 0; i < (int)dsYeuCau.size(); i++) {
                    dsYeuCau[i].hienThi();
                }

                break;
            }

            case 0:
                cout << "Quay lai menu chinh!\n";
                break;

            default:
                cout << "Lua chon khong hop le!\n";
        }

    } while (chon != 0);
}


// ============================================
// MAIN - CHAY THU RIENG TV4
// ============================================

int main() {

    vector<YeuCauBoiThuong> dsYeuCau;
    vector<HopDongBaoHiem> dsHopDong;

    // Tao hop dong mau de kiem thu
    HopDongBaoHiem hd(
        "HD001",
        "20260101",
        "20271231",
        15000000,
        18000000
    );

    hd.themPhamViBaoHiem("Tai nan");
    hd.themPhamViBaoHiem("Benh tat");

    dsHopDong.push_back(hd);

    int chon;

    do {

        cout << "\n========== CHUONG TRINH TV4 ==========\n";

        cout << "4. Nop yeu cau boi thuong\n";
        cout << "5. Xet duyet yeu cau boi thuong\n";
        cout << "0. Thoat chuong trinh\n";

        cout << "Nhap lua chon: ";

        if (!(cin >> chon)) {
            cin.clear();
            cin.ignore(10000, '\n');
            cout << "Lua chon khong hop le!\n";
            continue;
        }

        cin.ignore(10000, '\n');

        switch (chon) {

            case 4: {

                YeuCauBoiThuong yc;

                yc.nopYeuCauBoiThuong(dsYeuCau, dsHopDong);

                break;
            }

            case 5: {

                menuXetDuyet(dsYeuCau, dsHopDong);

                break;
            }

            case 0:

                cout << "Ket thuc chuong trinh!\n";

                break;

            default:

                cout << "Lua chon khong hop le!\n";
        }

    } while (chon != 0);

    return 0;
}
