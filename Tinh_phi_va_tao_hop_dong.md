// ===== PHAN 3. TV3 - STRATEGY: DA HINH CONG THUC PHI =====
class CongThucPhi {
public:
    virtual ~CongThucPhi() {}
    virtual double heSo(const KhachHang& kh, int thoiHan) const = 0;
    virtual string ten() const = 0;
    virtual double tinhPhi(double phiCoSo, const KhachHang& kh, int thoiHan) const = 0;
};
class PhiTheoTuoi : public CongThucPhi {
public:
    double heSo(const KhachHang& kh, int) const override {
        int t = kh.getTuoi();
        return t < 25 ? 0.9 : t <= 40 ? 1.0 : t <= 60 ? 1.2 : 1.5;
    }
    double tinhPhi(double phiCoSo, const KhachHang& kh, int h) const override {
        return round(phiCoSo * heSo(kh,h));
    }
    string ten() const override { return "Theo tuoi"; }
};
class PhiTheoRuiRo : public CongThucPhi {
public:
    double heSo(const KhachHang& kh, int) const override {
        switch (kh.getMucRuiRo()) {
            case MucRuiRo::Thap: return 0.9;
            case MucRuiRo::Cao: return 1.3;
            default: return 1.0;
        }
    }
    double tinhPhi(double phiCoSo, const KhachHang& kh, int h) const override {
        return round(phiCoSo * heSo(kh,h));
    }
    string ten() const override { return "Theo rui ro"; }
};
class PhiTheoThoiHan : public CongThucPhi {
public:
    double heSo(const KhachHang&, int h) const override {
        return h <= 5 ? 1.0 : h <= 10 ? 0.95 : 0.9;
    }
    double tinhPhi(double phiCoSo, const KhachHang& kh, int h) const override {
        return round(phiCoSo * heSo(kh,h));
    }
    string ten() const override { return "Theo thoi han"; }
};
// ===== PHAN 7. TV3 - FACTORY TAO HOP DONG =====
class HopDongFactory {
public:
    static unique_ptr<HopDongBaoHiem> taoHopDong(LoaiBaoHiem loai) {
        switch (loai) {
            case LoaiBaoHiem::NhanTho: return unique_ptr<HopDongBaoHiem>(new BaoHiemNhanTho);
            case LoaiBaoHiem::SucKhoe: return unique_ptr<HopDongBaoHiem>(new BaoHiemSucKhoe);
            case LoaiBaoHiem::SucKhoeCaoCap: return unique_ptr<HopDongBaoHiem>(new BaoHiemSucKhoeCaoCap);
            case LoaiBaoHiem::XeCoGioi: return unique_ptr<HopDongBaoHiem>(new BaoHiemXeCoGioi);
        }
        return nullptr;
    }
};
// ===== PHAN 10. TV3 - CHON CONG THUC VA GHI NHAN THU PHI =====
void CongTyBaoHiem::chonCongThucTinhPhi() {
    if (dsHopDong.empty()) { cout << "Chua co hop dong!\n"; return; }
    while (true) {
        hienThiHopDong(true);
        int n = nhapSoNguyen("Chon STT HD (0. Quay lai): ",0,dsHopDong.size());
        if (!n) return;
        HopDongBaoHiem& hd = *dsHopDong[n-1];
        if (hd.daDongPhi()) { cout << "HD da thu phi, khong duoc thu lai hoac doi cong thuc!\n"; continue; }
        cout << "HD dang chon: " << hd.getMaHD() << " - " << hd.getKhachHang().getHoTen()
             << "\n1. Theo tuoi\n2. Theo muc do rui ro\n3. Theo thoi han\n0. Quay lai danh sach\n";
        int c = nhapSoNguyen("Chon cong thuc: ",0,3);
        if (!c) continue;
        unique_ptr<CongThucPhi> ct;
        switch (c) {
            case 1: ct.reset(new PhiTheoTuoi); break;
            case 2: ct.reset(new PhiTheoRuiRo); break;
            case 3: ct.reset(new PhiTheoThoiHan); break;
        }
        hd.setCongThucPhi(move(ct));
        // Bang ket qua: hien thi tat ca so lieu can thiet truoc khi thu phi.
        ostringstream heSo;
        heSo << fixed << setprecision(2) << hd.getHeSo();
        cout << "\nKET QUA TINH PHI (VND)\n";
        inBang({"Noi dung","Ket qua"}, {
            {"Ma hop dong",hd.getMaHD()},
            {"Khach hang",hd.getKhachHang().getHoTen()},
            {"Loai bao hiem",hd.tenLoai()},
            {"Cong thuc tinh phi",hd.getTenCongThuc()},
            {"Thoi han",soThanhChuoi(hd.getThoiHan())+" nam"},
            {"Phi co ban/nam",tien(hd.getPhiCoSo())},
            {"He so dieu chinh",heSo.str()},
            {"Phi bao hiem/nam",tien(hd.tinhPhi())},
            {"Tong phi toan thoi han",tien(hd.tongPhi())}
        });
        if (xacNhan("Xac nhan da dong du phi toan hop dong")) {
            if (ngayHomNay() > hd.getNgayKetThuc()) {
                // Cho phep nhap ngay thu thuc te trong qua khu de mo phong.
                cout << "HD da het han hien tai. Chi ghi nhan ngay thu thuc te truoc/vao ngay ket thuc.\n";
            }
            string ngay;
            do {
                ngay = nhapNgay("Ngay dong phi thuc te (YYYY-MM-DD): ");
                if (ngay > ngayHomNay() || ngay > hd.getNgayKetThuc())
                    cout << "Ngay dong phi khong duoc sau hom nay hoac sau khi HD ket thuc!\n";
            } while (ngay > ngayHomNay() || ngay > hd.getNgayKetThuc());
            if (hd.ghiNhanThuPhi(ngay)) cout << "Da ghi nhan thu: " << tien(hd.getPhiDaThu()) << " VND\n";
            else cout << "Khong the ghi nhan thu phi!\n";
        } else cout << "Chua ghi nhan thu phi.\n";
        cout << "\nKET QUA GHI NHAN THU PHI (VND)\n";
        inBang({"Ma HD","Tong phi","Da thu","Con phai thu","Ngay dong","Trang thai"}, {
            {hd.getMaHD(),tien(hd.tongPhi()),tien(hd.getPhiDaThu()),
             tien(hd.tongPhi()-hd.getPhiDaThu()),
             hd.daDongPhi() ? hd.getNgayDongPhi() : "-",
             hd.daDongPhi() ? "Da dong" : "Chua dong"}
        });
        cout << "1. Tinh phi HD khac\n2. Chuyen den nop yeu cau boi thuong\n0. Quay lai menu chinh\n";
        c = nhapSoNguyen("Lua chon: ",0,2);
        if (c!=1) { if (c==2) chuyenMenu=3; return; }
    }
}
