// NHOM 7 - CHU DE 17: BAO HIEM (MO PHONG)
// TV5 - QUAN LY VA TICH HOP HE THONG

```cpp
#include <iostream>
#include <iomanip>
#include <string>
#include <vector>
#include <sstream>
#include <memory>
#include <algorithm>
#include <ctime>
#include <cmath>
#include <stdexcept>
#include <cstdlib>
#include <utility>
using namespace std;

// ===== 1. KIEU DU LIEU VA HAM DUNG CHUNG =====

enum class LoaiBaoHiem { NhanTho = 1, SucKhoe, SucKhoeCaoCap, XeCoGioi };  // Cac loai bao hiem
enum class MucRuiRo { Thap = 1, TrungBinh, Cao };
enum class TrangThai { ChoDuyet, DaDuyet, TuChoi };
enum class GoiBaoHiemXe { CoBan = 1, MoRong };
enum class LoaiSuKien {
    TuVong = 1, ThuongTatToanBo, NhapVien, PhauThuat, KhamNgoaiTru,
    NhaKhoa, KhamDinhKy, VanChuyenCapCuu, VaCham, HuHongXe,
    HoaHoan, ThienTai, MatCapXe, Khac
};

const vector<string> tenSuKien = {
    "Tu vong", "Thuong tat toan bo va vinh vien", "Nam vien",
    "Phau thuat", "Kham ngoai tru", "Nha khoa", "Kham suc khoe dinh ky",
    "Van chuyen cap cuu", "Va cham xe", "Hu hong xe do tai nan",
    "Hoa hoan", "Thien tai", "Mat cap toan bo xe", "Su kien khac"
};
const vector<string> tenBaoHiem = {"Nhan tho", "Suc khoe", "SK cao cap", "Xe co gioi"};
const vector<string> tenRuiRo = {"Thap", "Trung binh", "Cao"};

int nhapSoNguyen(const string& thongBao, int nhoNhat, int lonNhat) {
    while (true) {
        string s;
        cout << thongBao;
        if (!getline(cin, s)) throw runtime_error("Ket thuc luong nhap.");
        istringstream in(s);
        int n;
        char du;
        if (in >> n && !(in >> du) && n >= nhoNhat && n <= lonNhat) return n;
        cout << "Nhap so nguyen tu " << nhoNhat << " den " << lonNhat << "!\n";
    }
}
// Chi nhap so VND nguyen, khong chen dau cham/phay phan cach hang nghin.
double nhapSoTien(const string& thongBao, double toiDa = 1e12) {
    while (true) {
        string s;
        cout << thongBao;
        if (!getline(cin, s)) throw runtime_error("Ket thuc luong nhap.");
        double n = 0;
        bool ok = !s.empty();
        for (char c : s) {
            if (c < '0' || c > '9') { ok = false; break; }
            n = n * 10 + c - '0';
            if (n > toiDa) { ok = false; break; }
        }
        if (ok && n > 0) return n;
        cout << "Nhap so tien nguyen duong, khong co dau phan cach, <= "
             << fixed << setprecision(0) << toiDa << "!\n";
    }
}
bool xacNhan(const string& thongBao) {
    while (true) {
        string s;
        cout << thongBao << " (Y/N): ";
        if (!getline(cin, s)) throw runtime_error("Ket thuc luong nhap.");
        if (s == "Y" || s == "y") return true;
        if (s == "N" || s == "n") return false;
        cout << "Chi nhap Y hoac N!\n";
    }
}
// Chuyen so nguyen sang chuoi de hien thi trong bang.
string soThanhChuoi(long long n) {
    ostringstream out;
    out << n;
    return out.str();
}
string tien(double n) {
    ostringstream out;
    out << fixed << setprecision(0) << n;
    string s = out.str();
    for (int i = static_cast<int>(s.size()) - 3; i > (s[0] == '-' ? 1 : 0); i -= 3)
        s.insert(i, ".");
    return s;
}
string phanTram(double r) {
    ostringstream out; out << r * 100 << "%"; return out.str();
}
int soNgayTrongThang(int y, int m) {
    const int d[] = {31,28,31,30,31,30,31,31,30,31,30,31};
    return d[m-1] + (m == 2 && (y%400 == 0 || (y%4 == 0 && y%100 != 0)));
}
string taoNgay(int y, int m, int d) {
    ostringstream s;
    s << setfill('0') << setw(4) << y << '-' << setw(2) << m << '-' << setw(2) << d;
    return s.str();
}
bool ngayHopLe(const string& s) {
    if (s.size() != 10 || s[4] != '-' || s[7] != '-') return false;
    for (size_t i = 0; i < s.size(); ++i)
        if (i != 4 && i != 7 && (s[i] < '0' || s[i] > '9')) return false;
    int y = atoi(s.substr(0,4).c_str()), m = atoi(s.substr(5,2).c_str()), d = atoi(s.substr(8,2).c_str());
    return y >= 1900 && m >= 1 && m <= 12 && d >= 1 && d <= soNgayTrongThang(y,m);
}
string nhapNgay(const string& thongBao) {
    while (true) {
        string s;
        cout << thongBao;
        if (!getline(cin, s)) throw runtime_error("Ket thuc luong nhap.");
        if (ngayHopLe(s)) return s;
        cout << "Ngay khong hop le. Dung YYYY-MM-DD!\n";
    }
}
string ngayHomNay() {
    time_t t = time(0); tm* p = localtime(&t);
    if (!p) throw runtime_error("Khong lay duoc ngay he thong.");
    return taoNgay(p->tm_year+1900, p->tm_mon+1, p->tm_mday);
}
// Bao hiem tu ngay bat dau den ngay truoc ngay ky niem cuoi.
// Neu ky niem 29/02 roi vao nam khong nhuan, dung ngay 01/03.
string tinhNgayKetThuc(const string& batDau, int nam) {
    int y = atoi(batDau.substr(0,4).c_str()) + nam;
    int m = atoi(batDau.substr(5,2).c_str()), d = atoi(batDau.substr(8,2).c_str());
    if (d > soNgayTrongThang(y,m)) { ++m; d = 1; }
    if (--d == 0) {
        if (--m == 0) { m = 12; --y; }
        d = soNgayTrongThang(y,m);
    }
    return taoNgay(y,m,d);
}
string tenTrangThai(TrangThai t) {
    if (t == TrangThai::DaDuyet) return "Da duyet";
    if (t == TrangThai::TuChoi) return "Tu choi";
    return "Cho duyet";
}
// Mot ham tao bang dung chung; cot tu gian theo du lieu.
void inBang(const vector<string>& tieuDe, const vector<vector<string>>& dong) {
    vector<size_t> w;
    for (const auto& s : tieuDe) w.push_back(s.size());
    for (const auto& r : dong)
        for (size_t i = 0; i < w.size(); ++i) w[i] = max(w[i], r[i].size());
    size_t n = 0; for (size_t x : w) n += x + 2;
    cout << string(n, '=') << '\n';
    for (size_t i = 0; i < w.size(); ++i) cout << left << setw(w[i]+2) << tieuDe[i];
    cout << '\n' << string(n, '-') << '\n';
    for (const auto& r : dong) {
        for (size_t i = 0; i < w.size(); ++i) cout << left << setw(w[i]+2) << r[i];
        cout << '\n';
    }
    if (dong.empty()) cout << "Chua co du lieu.\n";
    cout << string(n, '=') << '\n' << right;
}

// ===== KHOI A - HO TRO CHAY THU TV1-TV4 (KHONG TINH VAO CODE TV5) =====
// Khi ghep bai: thay ca khoi A bang cac lop that cua cac thanh vien.
// KhachHang duoc lay tu bai tong hop; hai lop con lai la mo hinh kiem thu.

class KhachHang {
private:
    string maKH, hoTen, soDienThoai, diaChi, ngheNghiep;
    int tuoi = 0;
    MucRuiRo mucRuiRo = MucRuiRo::TrungBinh;
public:
    void capNhat() {
        do {
            cout << "Ho va ten: ";
            if (!getline(cin, hoTen)) throw runtime_error("Ket thuc luong nhap.");
            if (hoTen.find_first_not_of(" \t\r") == string::npos)
                cout << "Khong duoc de trong!\n";
        } while (hoTen.find_first_not_of(" \t\r") == string::npos);
        do {
            cout << "So dien thoai: ";
            if (!getline(cin, soDienThoai)) throw runtime_error("Ket thuc luong nhap.");
            if (soDienThoai.find_first_not_of(" \t\r") == string::npos)
                cout << "Khong duoc de trong!\n";
        } while (soDienThoai.find_first_not_of(" \t\r") == string::npos);
        do {
            cout << "Dia chi: ";
            if (!getline(cin, diaChi)) throw runtime_error("Ket thuc luong nhap.");
            if (diaChi.find_first_not_of(" \t\r") == string::npos)
                cout << "Khong duoc de trong!\n";
        } while (diaChi.find_first_not_of(" \t\r") == string::npos);
        tuoi = nhapSoNguyen("Tuoi: ", 0, 120);
        do {
            cout << "Nghe nghiep: ";
            if (!getline(cin, ngheNghiep)) throw runtime_error("Ket thuc luong nhap.");
            if (ngheNghiep.find_first_not_of(" \t\r") == string::npos)
                cout << "Khong duoc de trong!\n";
        } while (ngheNghiep.find_first_not_of(" \t\r") == string::npos);
        cout << "1. Thap  2. Trung binh  3. Cao\n";
        mucRuiRo = static_cast<MucRuiRo>(nhapSoNguyen("Muc rui ro nghe nghiep: ",1,3));
    }
    void nhap() {
        string ma;
        do {
            cout << "Ma khach hang: ";
            if (!getline(cin, ma)) throw runtime_error("Ket thuc luong nhap.");
            if (ma.empty() || ma.find_first_of(" \t\r") != string::npos)
                cout << "Ma khong duoc rong hoac chua khoang trang!\n";
        } while (ma.empty() || ma.find_first_of(" \t\r") != string::npos);
        nhap(ma);
    }
    void nhap(const string& ma) { maKH = ma; capNhat(); }
    string getMaKH() const { return maKH; }
    string getHoTen() const { return hoTen; }
    int getTuoi() const { return tuoi; }
    MucRuiRo getMucRuiRo() const { return mucRuiRo; }
    vector<string> dongBang(int stt) const {
        return {soThanhChuoi(stt), maKH, hoTen, soDienThoai, diaChi,
                soThanhChuoi(tuoi), ngheNghiep, tenRuiRo[int(mucRuiRo)-1]};
    }
    void xuat() const {
        cout << "Ma KH: " << maKH << "\nHo ten: " << hoTen
             << "\nSDT: " << soDienThoai << "\nDia chi: " << diaChi
             << "\nTuoi: " << tuoi << "\nNghe nghiep: " << ngheNghiep
             << "\nRui ro: " << tenRuiRo[int(mucRuiRo)-1] << '\n';
    }
};

// Luu thong tin hop dong toi thieu de TV5 hien thi, tra cuu, thong ke.
class HopDongBaoHiem {
private:
    string maHD, congThuc = "Chua chon";
    KhachHang khachHang;
    LoaiBaoHiem loai;
    int thoiHan;
    double hanMuc, phiCoSo, phiNam = 0, phiDaThu = 0, tienDaChi = 0;
public:
    HopDongBaoHiem(const string& ma, const KhachHang& kh, int l,
                   int nam, double hm, double phi)
        : maHD(ma), khachHang(kh), loai(static_cast<LoaiBaoHiem>(l)),
          thoiHan(nam), hanMuc(hm), phiCoSo(phi) {}
    string getMaHD() const { return maHD; }
    string getMaKH() const { return khachHang.getMaKH(); }
    const KhachHang& getKhachHang() const { return khachHang; }
    LoaiBaoHiem getLoaiBaoHiem() const { return loai; }
    string tenLoai() const { return tenBaoHiem[int(loai)-1]; }
    int getThoiHan() const { return thoiHan; }
    double getPhiCoSo() const { return phiCoSo; }
    string getTenCongThuc() const { return congThuc; }
    double tinhPhi() const { return phiNam; }
    double getPhiDaThu() const { return phiDaThu; }
    double getTienDaBoiThuong() const { return tienDaChi; }
    double hanMucConLai() const { return hanMuc-tienDaChi; }
    bool daDongPhi() const { return phiDaThu > 0; }
    void ganKetQuaThuPhi(const string& ct, double phi, bool thu) {
        congThuc = ct;
        phiNam = phi;
        if (thu) phiDaThu = phiNam*thoiHan;
    }
    void ghiNhanChiThu(double n) { tienDaChi += n; }
    void xuat() const {
        cout << "\nHOP DONG KIEM THU (VND)\n";
        inBang({"Noi dung","Thong tin"}, {
            {"Ma HD",maHD},{"Ma KH",getMaKH()},{"Ho ten",khachHang.getHoTen()},
            {"Loai BH",tenLoai()},{"Thoi han",soThanhChuoi(thoiHan)+" nam"},
            {"Han muc",tien(hanMuc)},{"Phi co ban/nam",tien(phiCoSo)},
            {"Cong thuc",congThuc},{"Phi BH/nam",congThuc=="Chua chon"?"-":tien(phiNam)},
            {"Da thu",tien(phiDaThu)},{"Da chi",tien(tienDaChi)},
            {"Han muc con lai",tien(hanMucConLai())}
        });
    }
};

// Mau du lieu yeu cau, khong thay the nghiep vu xet duyet cua TV4.
class YeuCauBoiThuong {
private:
    string maYC, maHD;
    LoaiSuKien suKien;
    double soTienYeuCau, soTienDuyet = 0;
    TrangThai trangThai = TrangThai::ChoDuyet;
public:
    YeuCauBoiThuong(const string& yc, const string& hd, int sk, double tienYC)
        : maYC(yc), maHD(hd), suKien(static_cast<LoaiSuKien>(sk)), soTienYeuCau(tienYC) {}
    string getMaYC() const { return maYC; }
    string getMaHD() const { return maHD; }
    LoaiSuKien getLoaiSuKien() const { return suKien; }
    double getSoTienYeuCau() const { return soTienYeuCau; }
    double getSoTienDuocDuyet() const { return soTienDuyet; }
    TrangThai getTrangThai() const { return trangThai; }
    void ganKetQuaThu(double n) {
        soTienDuyet = n;
        trangThai = n > 0 ? TrangThai::DaDuyet : TrangThai::TuChoi;
    }
    void xuat() const {
        inBang({"Ma YC","Ma HD","Su kien","Tien YC","Tien duyet","Trang thai"}, {
            {maYC,maHD,tenSuKien[int(suKien)-1],tien(soTienYeuCau),
             tien(soTienDuyet),tenTrangThai(trangThai)}
        });
    }
};
// ===== HET KHOI A =====

// ===== 2. LOP CONG TY BAO HIEM: BA DANH SACH CHUNG =====
class CongTyBaoHiem {
private:
    vector<KhachHang> dsKhachHang; // Danh sach KH do TV1 nhap.
    vector<unique_ptr<HopDongBaoHiem>> dsHopDong; // HD cua bon loai bao hiem.
    vector<YeuCauBoiThuong> dsYeuCau; // Yeu cau do TV4 xu ly.
    int chuyenMenu = 0; // Chuyen den chuc nang tiep theo khi can.
    KhachHang* timKhachHang(const string& ma) {
        for (auto& kh : dsKhachHang) if (kh.getMaKH() == ma) return &kh;
        return nullptr;
    }
    HopDongBaoHiem* timHopDong(const string& ma) const {
        for (const auto& hd : dsHopDong) if (hd->getMaHD() == ma) return hd.get();
        return nullptr;
    }
    YeuCauBoiThuong* timYeuCau(const string& ma) {
        for (auto& yc : dsYeuCau) if (yc.getMaYC() == ma) return &yc;
        return nullptr;
    }
    void hienThiKhachHang() const;
    void hienThiHopDong(bool tinhPhi = false) const;
    void hienThiYeuCau(bool choDuyet = false) const;
    // Chi khai bao de TV5 goi; TV1-TV4 viet noi dung cac ham nay.
    void nhapKhachHang();         // TV1
    void lapHopDong();            // TV1 + TV2
    void chonCongThucTinhPhi();   // TV3
    void nopYeuCauBoiThuong();    // TV4
    void xetDuyet();             // TV4
    // Cac ham con lai do TV5 trien khai.
    void traCuuHopDong();
    void thongKe() const;
    void hienThiMenu() const;
public:
    void chay();
};

// ===== 3. CAC BANG DU LIEU =====
void CongTyBaoHiem::hienThiKhachHang() const {
    cout << "\nDANH SACH KHACH HANG\n";
    vector<vector<string>> r;
    for (size_t i=0; i<dsKhachHang.size(); ++i) r.push_back(dsKhachHang[i].dongBang(i+1));
    inBang({"STT","Ma KH","Ho va ten","SDT","Dia chi","Tuoi","Nghe nghiep","Rui ro"},r);
}
void CongTyBaoHiem::hienThiHopDong(bool choTinhPhi) const {
    cout << (choTinhPhi ? "\nDANH SACH HOP DONG - TINH PHI (VND)\n" : "\nDANH SACH HOP DONG\n");
    vector<string> t = {"STT","Ma KH","Ma HD","Ten KH","Loai BH"};
    if (choTinhPhi) t.insert(t.end(), {"Tuoi","Rui ro","Thoi han","Phi CB/nam","Phi BH/nam"});
    else t.push_back("Han muc con lai");
    t.push_back("Dong phi");
    vector<vector<string>> r;
    for (size_t i=0; i<dsHopDong.size(); ++i) {
        const auto& h = dsHopDong[i]; const auto& kh = h->getKhachHang();
        vector<string> d = {soThanhChuoi(i+1),h->getMaKH(),h->getMaHD(),kh.getHoTen(),h->tenLoai()};
        if (choTinhPhi) d.insert(d.end(), {soThanhChuoi(kh.getTuoi()),tenRuiRo[int(kh.getMucRuiRo())-1],
            soThanhChuoi(h->getThoiHan())+" nam",tien(h->getPhiCoSo()),
            h->getTenCongThuc() == "Chua chon" ? "-" : tien(h->tinhPhi())});
        else d.push_back(tien(h->hanMucConLai()));
        d.push_back(h->daDongPhi() ? "Da dong" : "Chua dong"); r.push_back(d);
    }
    inBang(t,r);
}
void CongTyBaoHiem::hienThiYeuCau(bool choDuyet) const {
    cout << "\n" << (choDuyet ? "YEU CAU CHO XET DUYET" : "DANH SACH YEU CAU BOI THUONG") << '\n';
    vector<vector<string>> r;
    for (const auto& yc : dsYeuCau) {
        if (choDuyet && yc.getTrangThai()!=TrangThai::ChoDuyet) continue;
        HopDongBaoHiem* h = timHopDong(yc.getMaHD());
        r.push_back({soThanhChuoi(r.size()+1),yc.getMaYC(),yc.getMaHD(),
            h ? h->getKhachHang().getHoTen() : "-", h ? h->tenLoai() : "-",
            tenSuKien[int(yc.getLoaiSuKien())-1],tien(yc.getSoTienYeuCau()),
            tien(yc.getSoTienDuocDuyet()),tenTrangThai(yc.getTrangThai())});
    }
    inBang({"STT","Ma YC","Ma HD","Ten KH","Loai BH","Su kien","Tien YC","Tien duyet","Trang thai"},r);
}

// ===== KHOI B - HAM NGHIEP VU CHAY THU (KHONG TINH VAO CODE TV5) =====
// Thay khoi B bang cac ham that cua TV1-TV4 khi ghep bai.

void CongTyBaoHiem::nhapKhachHang() {
    if (dsKhachHang.empty())
        cout << "BAN CHAY THU TV5 - Ket qua phi va boi thuong do nguoi dung nhap gia dinh.\n";
    int n = nhapSoNguyen("Nhap so luong khach hang: ",1,1000);
    for (int i=0; i<n; ++i) {
        cout << "\n--- KHACH HANG " << dsKhachHang.size()+1 << " ---\n";
        string ma;
        do {
            do {
                cout << "Ma khach hang: ";
                if (!getline(cin, ma)) throw runtime_error("Ket thuc luong nhap.");
                if (ma.empty() || ma.find_first_of(" \t\r") != string::npos)
                    cout << "Ma khong duoc rong hoac chua khoang trang!\n";
            } while (ma.empty() || ma.find_first_of(" \t\r") != string::npos);
            if (timKhachHang(ma)) cout << "Ma KH bi trung!\n";
        } while (timKhachHang(ma));
        KhachHang kh; kh.nhap(ma);
        dsKhachHang.push_back(kh);
    }
}

void CongTyBaoHiem::lapHopDong() {
    if (dsKhachHang.empty()) { cout << "Chua co khach hang!\n"; return; }
    while (true) {
        hienThiKhachHang();
        int n = nhapSoNguyen("Chon STT KH (0. Quay lai): ",0,dsKhachHang.size());
        if (n == 0) return;
        string ma;
        cout << "Ma hop dong: ";
        if (!getline(cin,ma)) throw runtime_error("Ket thuc luong nhap.");
        if (ma.empty() || ma.find_first_of(" \t\r") != string::npos || timHopDong(ma)) {
            cout << "Ma HD rong, chua khoang trang hoac bi trung!\n"; continue;
        }
        for (size_t i=0; i<tenBaoHiem.size(); ++i)
            cout << i+1 << ". " << tenBaoHiem[i] << '\n';
        int loai = nhapSoNguyen("Chon loai BH (0. Quay lai): ",0,4);
        if (loai == 0) return;
        int nam = nhapSoNguyen("Thoi han (nam): ",1,50);
        double hanMuc = nhapSoTien("Han muc bao hiem (VND): ");
        double phi = nhapSoTien("Nhap phi co ban/nam de kiem thu (VND): ");
        unique_ptr<HopDongBaoHiem> hd(new HopDongBaoHiem(ma,dsKhachHang[n-1],loai,nam,hanMuc,phi));
        hd->xuat();
        if (xacNhan("Xac nhan lap hop dong kiem thu")) dsHopDong.push_back(move(hd));
        hienThiHopDong();
        if (!nhapSoNguyen("1. Lap them HD; 0. Quay lai: ",0,1)) return;
    }
}
void CongTyBaoHiem::chonCongThucTinhPhi() {
    if (dsHopDong.empty()) { cout << "Chua co hop dong!\n"; return; }
    while (true) {
        hienThiHopDong(true);
        int n = nhapSoNguyen("Chon STT HD (0. Quay lai): ",0,dsHopDong.size());
        if (!n) return;
        HopDongBaoHiem& hd = *dsHopDong[n-1];
        if (hd.daDongPhi()) { cout << "HD da dong phi!\n"; continue; }
        cout << "1. Theo tuoi\n2. Theo rui ro\n3. Theo thoi han\n";
        const string ct[] = {"Theo tuoi","Theo rui ro","Theo thoi han"};
        int c = nhapSoNguyen("Chon cong thuc: ",1,3);
        // Chi nhap ket qua gia dinh, khong tinh cong thuc cua TV3.
        double phi = nhapSoTien("Nhap phi BH/nam sau tinh de kiem thu (VND): ");
        cout << "\nKET QUA TINH PHI KIEM THU (VND)\n";
        inBang({"Noi dung","Ket qua"}, {
            {"Ma HD",hd.getMaHD()},{"Cong thuc",ct[c-1]},
            {"Phi co ban/nam",tien(hd.getPhiCoSo())},{"Phi BH/nam",tien(phi)},
            {"Tong phi",tien(phi*hd.getThoiHan())}
        });
        bool thu = xacNhan("Xac nhan da dong phi");
        hd.ganKetQuaThuPhi(ct[c-1],phi,thu);
        inBang({"Ma HD","Tong phi","Da thu","Trang thai"}, {
            {hd.getMaHD(),tien(phi*hd.getThoiHan()),tien(hd.getPhiDaThu()),thu?"Da dong":"Chua dong"}
        });
        if (!nhapSoNguyen("1. Tinh HD khac; 0. Quay lai: ",0,1)) return;
    }
}
void CongTyBaoHiem::nopYeuCauBoiThuong() {
    if (dsHopDong.empty()) { cout << "Chua co hop dong!\n"; return; }
    hienThiHopDong();
    int n = nhapSoNguyen("Chon STT HD (0. Quay lai): ",0,dsHopDong.size());
    if (!n) return;
    string ma;
    cout << "Ma yeu cau: ";
    if (!getline(cin,ma)) throw runtime_error("Ket thuc luong nhap.");
    if (ma.empty() || ma.find_first_of(" \t\r") != string::npos || timYeuCau(ma)) {
        cout << "Ma YC rong, chua khoang trang hoac bi trung!\n"; return;
    }
    for (size_t i=0;i<tenSuKien.size();++i) cout << i+1 << ". " << tenSuKien[i] << '\n';
    int sk = nhapSoNguyen("Chon su kien: ",1,tenSuKien.size());
    double nYC = nhapSoTien("So tien yeu cau (VND): ");
    if (xacNhan("Xac nhan nop yeu cau kiem thu"))
        dsYeuCau.push_back(YeuCauBoiThuong(ma,dsHopDong[n-1]->getMaHD(),sk,nYC));
    hienThiYeuCau();
}
void CongTyBaoHiem::xetDuyet() {
    vector<size_t> cho;
    for (size_t i=0;i<dsYeuCau.size();++i)
        if (dsYeuCau[i].getTrangThai()==TrangThai::ChoDuyet) cho.push_back(i);
    hienThiYeuCau(true);
    if (cho.empty()) { cout << "Khong co yeu cau cho duyet.\n"; return; }
    int n = nhapSoNguyen("Chon STT YC (0. Quay lai): ",0,cho.size());
    if (!n) return;
    YeuCauBoiThuong& yc = dsYeuCau[cho[n-1]];
    HopDongBaoHiem* hd = timHopDong(yc.getMaHD());
    double chi = 0;
    // Nhap ket qua kiem thu, KHONG tu dong kiem tra pham vi hay tinh boi thuong.
    cout << "Nhap ket qua gia dinh cua TV4 de kiem thu.\n";
    if (hd && hd->daDongPhi() && hd->hanMucConLai()>0 && xacNhan("Duyet yeu cau kiem thu"))
        chi = nhapSoTien("So tien duyet (VND): ",min(yc.getSoTienYeuCau(),hd->hanMucConLai()));
    if (xacNhan("Xac nhan ket qua kiem thu")) {
        yc.ganKetQuaThu(chi);
        if (chi > 0) hd->ghiNhanChiThu(chi);
    }
    hienThiYeuCau();
}
// ===== HET KHOI B =====

// ===== 4. TRA CUU HOP DONG =====
void CongTyBaoHiem::traCuuHopDong() {
    while (true) {
        cout << "\nTRA CUU HOP DONG\n1. Hien thi danh sach HD\n2. Theo ma HD\n3. Theo ma KH\n0. Quay lai\n";
        int c = nhapSoNguyen("Lua chon: ",0,3);
        if (!c) return;
        if (c==1) { hienThiHopDong(); continue; }
        string ma;
        do {
            cout << (c == 2 ? "Ma HD: " : "Ma KH: ");
            if (!getline(cin, ma)) throw runtime_error("Ket thuc luong nhap.");
            if (ma.empty() || ma.find_first_of(" \t\r") != string::npos)
                cout << "Ma khong duoc rong hoac chua khoang trang!\n";
        } while (ma.empty() || ma.find_first_of(" \t\r") != string::npos);
        bool co = false;
        for (const auto& h : dsHopDong) {
            if ((c==2 ? h->getMaHD() : h->getMaKH()) != ma) continue;
            co = true; h->xuat();
            cout << "Cac yeu cau lien quan:\n";
            bool coYC = false;
            for (const auto& yc : dsYeuCau)
                if (yc.getMaHD()==h->getMaHD()) { yc.xuat(); coYC = true; }
            if (!coYC) cout << "Chua co yeu cau.\n";
        }
        if (!co) cout << "Khong tim thay hop dong!\n";
    }
}

// ===== 5. THONG KE PHI THU VA TIEN CHI =====
void CongTyBaoHiem::thongKe() const {
    int sl[4]={}, daDong=0, trangThai[3]={};
    double thu[4]={}, chi[4]={}, tongThu=0, tongChi=0;
    for (const auto& hd : dsHopDong) {
        int i = int(hd->getLoaiBaoHiem())-1;
        ++sl[i]; thu[i]+=hd->getPhiDaThu(); chi[i]+=hd->getTienDaBoiThuong();
        if (hd->daDongPhi()) ++daDong;
    }
    for (const auto& yc : dsYeuCau) ++trangThai[int(yc.getTrangThai())];
    vector<vector<string>> r;
    for (int i=0;i<4;++i) {
        r.push_back({tenBaoHiem[i],soThanhChuoi(sl[i]),tien(thu[i]),tien(chi[i])});
        tongThu+=thu[i]; tongChi+=chi[i];
    }
    r.push_back({"TONG",soThanhChuoi(dsHopDong.size()),tien(tongThu),tien(tongChi)});
    cout << "\nTHONG KE PHI THU, TIEN CHI (VND)\n";
    inBang({"Loai bao hiem","So HD","Phi da thu","Tien da chi"},r);
    cout << "Tong KH: " << dsKhachHang.size() << "\nHD da dong: " << daDong
         << "\nHD chua dong: " << dsHopDong.size()-daDong
         << "\nTong YC: " << dsYeuCau.size()
         << "\nCho duyet: " << trangThai[0] << "\nDa duyet: " << trangThai[1]
         << "\nTu choi: " << trangThai[2] << "\nChenh lech thu chi: " << tien(tongThu-tongChi) << " VND\n";
}

// ===== 6. MENU VA DIEU PHOI HE THONG =====
void CongTyBaoHiem::hienThiMenu() const {
    cout << "\n=====================================================\n"
         << "         HE THONG QUAN LY CONG TY BAO HIEM\n"
         << "=====================================================\n"
         << "1. Lap hop dong bao hiem\n"
         << "2. Chon cong thuc tinh phi\n3. Nop yeu cau boi thuong\n"
         << "4. Xet duyet yeu cau boi thuong\n5. Tra cuu hop dong\n"
         << "6. Thong ke phi thu, tien chi\n0. Thoat chuong trinh\n"
         << "=====================================================\n";
}
void CongTyBaoHiem::chay() {
    // TV1: Nhap tat ca khach hang truoc khi vao menu chinh.
    cout << "\n========== NHAP DANH SACH KHACH HANG ==========\n";
    do {
        nhapKhachHang();
        cout << "\n1. Nhap them khach hang\n0. Ket thuc nhap danh sach\n";
    } while (nhapSoNguyen("Lua chon: ",0,1) == 1);
    hienThiKhachHang();

    // TV5: Menu chinh chi xuat hien sau khi nhap xong.
    while (true) {
        int c = chuyenMenu; chuyenMenu=0;
        if (!c) { hienThiMenu(); c=nhapSoNguyen("Nhap lua chon: ",0,6); }
        switch (c) {
            case 0: cout << "Da thoat chuong trinh.\n"; return;
            case 1: lapHopDong(); break;
            case 2: chonCongThucTinhPhi(); break;
            case 3: nopYeuCauBoiThuong(); break;
            case 4: xetDuyet(); break;
            case 5: traCuuHopDong(); break;
            case 6: thongKe(); break;
        }
    }
}

// ===== 7. HAM MAIN DUY NHAT =====
int main() {
    try {
        CongTyBaoHiem congTy;
        congTy.chay();
    } catch (const exception& e) {
        cout << "\n" << e.what() << "\nChuong trinh ket thuc.\n";
    }
    return 0;
}
```
