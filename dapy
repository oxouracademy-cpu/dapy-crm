import { useState, useEffect } from "react";
import {
  BarChart, Bar, LineChart, Line, AreaChart, Area, PieChart, Pie, Cell,
  XAxis, YAxis, CartesianGrid, Tooltip, ResponsiveContainer, Legend
} from "recharts";

// ─── MOCK DATA ───────────────────────────────────────────────────────────────
const USERS = [
  { id: "admin1", email: "admin@dapy.com", password: "admin123", role: "admin", name: "Arjun Mehta", avatar: "AM", dept: "Administration" },
  { id: "emp1", email: "rahul@dapy.com", password: "emp123", role: "employee", name: "Rahul Sharma", avatar: "RS", dept: "Engineering", empId: "EMP001" },
  { id: "emp2", email: "priya@dapy.com", password: "emp123", role: "employee", name: "Priya Patel", avatar: "PP", dept: "HR", empId: "EMP002" },
  { id: "emp3", email: "amit@dapy.com", password: "emp123", role: "employee", name: "Amit Kumar", avatar: "AK", dept: "Sales", empId: "EMP003" },
];

const initialEmployees = [
  { id: "emp1", empId: "EMP001", name: "Rahul Sharma", email: "rahul@dapy.com", phone: "9876543210", dept: "Engineering", role: "Senior Developer", salary: 85000, joinDate: "2022-03-15", status: "active", avatar: "RS" },
  { id: "emp2", empId: "EMP002", name: "Priya Patel", email: "priya@dapy.com", phone: "9876543211", dept: "HR", role: "HR Manager", salary: 70000, joinDate: "2021-07-01", status: "active", avatar: "PP" },
  { id: "emp3", empId: "EMP003", name: "Amit Kumar", email: "amit@dapy.com", phone: "9876543212", dept: "Sales", role: "Sales Executive", salary: 55000, joinDate: "2023-01-10", status: "active", avatar: "AK" },
  { id: "emp4", empId: "EMP004", name: "Sneha Singh", email: "sneha@dapy.com", phone: "9876543213", dept: "Marketing", role: "Marketing Lead", salary: 65000, joinDate: "2022-09-20", status: "active", avatar: "SS" },
  { id: "emp5", empId: "EMP005", name: "Vikram Joshi", email: "vikram@dapy.com", phone: "9876543214", dept: "Engineering", role: "Backend Dev", salary: 75000, joinDate: "2021-12-05", status: "active", avatar: "VJ" },
  { id: "emp6", empId: "EMP006", name: "Kavya Nair", email: "kavya@dapy.com", phone: "9876543215", dept: "Finance", role: "Accountant", salary: 60000, joinDate: "2023-04-01", status: "active", avatar: "KN" },
];

const generateAttendance = () => {
  const records = [];
  for (let i = 29; i >= 0; i--) {
    const d = new Date(); d.setDate(d.getDate() - i);
    const date = d.toISOString().split("T")[0];
    const day = d.getDay();
    if (day === 0 || day === 6) continue;
    initialEmployees.forEach(emp => {
      const r = Math.random();
      records.push({
        id: `${emp.id}-${date}`, empId: emp.id, date,
        status: r > 0.12 ? (r > 0.87 ? "late" : "present") : "absent",
        checkIn: r > 0.12 ? (r > 0.87 ? "10:18" : "09:05") : null,
        checkOut: r > 0.12 ? "18:30" : null,
      });
    });
  }
  return records;
};

const initialLeaves = [
  { id: "L1", empId: "emp1", empName: "Rahul Sharma", type: "Sick", from: "2025-03-10", to: "2025-03-11", days: 2, reason: "Fever", status: "approved", appliedOn: "2025-03-08" },
  { id: "L2", empId: "emp3", empName: "Amit Kumar", type: "Casual", from: "2025-03-18", to: "2025-03-18", days: 1, reason: "Personal work", status: "pending", appliedOn: "2025-03-12" },
  { id: "L3", empId: "emp4", empName: "Sneha Singh", type: "Earned", from: "2025-03-20", to: "2025-03-22", days: 3, reason: "Vacation", status: "pending", appliedOn: "2025-03-13" },
];

const revenueData = [
  { month: "Oct", revenue: 420000, target: 400000 },
  { month: "Nov", revenue: 380000, target: 420000 },
  { month: "Dec", revenue: 510000, target: 450000 },
  { month: "Jan", revenue: 465000, target: 480000 },
  { month: "Feb", revenue: 530000, target: 500000 },
  { month: "Mar", revenue: 490000, target: 520000 },
];

const deptData = [
  { name: "Engineering", value: 35, color: "#3B82F6" },
  { name: "Sales", value: 25, color: "#F97316" },
  { name: "HR", value: 15, color: "#10B981" },
  { name: "Marketing", value: 15, color: "#8B5CF6" },
  { name: "Finance", value: 10, color: "#F59E0B" },
];

// ─── HELPERS ─────────────────────────────────────────────────────────────────
const today = new Date().toISOString().split("T")[0];
const fmt = (n) => "₹" + n.toLocaleString("en-IN");
const statusColor = { present: "#10B981", absent: "#EF4444", late: "#F59E0B", "half-day": "#3B82F6" };
const leaveStatusColor = { approved: "#10B981", pending: "#F59E0B", rejected: "#EF4444" };

// ─── ICONS (inline SVG) ───────────────────────────────────────────────────────
const Icon = ({ name, size = 18, color = "currentColor" }) => {
  const icons = {
    dashboard: <><rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="3" y="14" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/></>,
    employees: <><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></>,
    attendance: <><rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></>,
    payroll: <><line x1="12" y1="1" x2="12" y2="23"/><path d="M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6"/></>,
    leave: <><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/></>,
    reports: <><line x1="18" y1="20" x2="18" y2="10"/><line x1="12" y1="20" x2="12" y2="4"/><line x1="6" y1="20" x2="6" y2="14"/></>,
    settings: <><circle cx="12" cy="12" r="3"/><path d="M19.07 4.93l-1.41 1.41M4.93 4.93l1.41 1.41M20.49 12H22M2 12h1.51M19.07 19.07l-1.41-1.41M4.93 19.07l1.41-1.41M12 20.49V22M12 2v1.51"/></>,
    sun: <><circle cx="12" cy="12" r="5"/><line x1="12" y1="1" x2="12" y2="3"/><line x1="12" y1="21" x2="12" y2="23"/><line x1="4.22" y1="4.22" x2="5.64" y2="5.64"/><line x1="18.36" y1="18.36" x2="19.78" y2="19.78"/><line x1="1" y1="12" x2="3" y2="12"/><line x1="21" y1="12" x2="23" y2="12"/><line x1="4.22" y1="19.78" x2="5.64" y2="18.36"/><line x1="18.36" y1="5.64" x2="19.78" y2="4.22"/></>,
    moon: <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/>,
    logout: <><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/><polyline points="16 17 21 12 16 7"/><line x1="21" y1="12" x2="9" y2="12"/></>,
    check: <polyline points="20 6 9 17 4 12"/>,
    x: <><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></>,
    plus: <><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></>,
    edit: <><path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"/><path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"/></>,
    trash: <><polyline points="3 6 5 6 21 6"/><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a1 1 0 0 1 1-1h4a1 1 0 0 1 1 1v2"/></>,
    bell: <><path d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.73 21a2 2 0 0 1-3.46 0"/></>,
    download: <><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></>,
    clock: <><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></>,
    user: <><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></>,
    home: <><path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/><polyline points="9 22 9 12 15 12 15 22"/></>,
    menu: <><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="18" x2="21" y2="18"/></>,
    search: <><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></>,
    chevron: <polyline points="9 18 15 12 9 6"/>,
    info: <><circle cx="12" cy="12" r="10"/><line x1="12" y1="16" x2="12" y2="12"/><line x1="12" y1="8" x2="12.01" y2="8"/></>,
    briefcase: <><rect x="2" y="7" width="20" height="14" rx="2"/><path d="M16 21V5a2 2 0 0 0-2-2h-4a2 2 0 0 0-2 2v16"/></>,
    contacts: <><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><line x1="23" y1="11" x2="17" y2="11"/><line x1="20" y1="8" x2="20" y2="14"/></>,
  };
  return (
    <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
      {icons[name] || <circle cx="12" cy="12" r="10"/>}
    </svg>
  );
};

// ─── MAIN APP ─────────────────────────────────────────────────────────────────
export default function DapyCRM() {
  const [theme, setTheme] = useState("dark");
  const [currentUser, setCurrentUser] = useState(null);
  const [employees, setEmployees] = useState(initialEmployees);
  const [attendance, setAttendance] = useState(generateAttendance);
  const [leaves, setLeaves] = useState(initialLeaves);
  const [toast, setToast] = useState(null);

  const isDark = theme === "dark";

  const showToast = (msg, type = "success") => {
    setToast({ msg, type });
    setTimeout(() => setToast(null), 3000);
  };

  const login = (email, password) => {
    const user = USERS.find(u => u.email === email && u.password === password);
    if (user) { setCurrentUser(user); return true; }
    return false;
  };

  const logout = () => setCurrentUser(null);

  const css = {
    bg: isDark ? "#0D1117" : "#F1F5F9",
    card: isDark ? "#161B22" : "#FFFFFF",
    sidebar: isDark ? "#0D1117" : "#1E293B",
    border: isDark ? "#30363D" : "#E2E8F0",
    text: isDark ? "#E6EDF3" : "#1E293B",
    textMuted: isDark ? "#8B949E" : "#64748B",
    accent: "#3B82F6",
    orange: "#F97316",
    green: "#10B981",
    red: "#EF4444",
    yellow: "#F59E0B",
    purple: "#8B5CF6",
    input: isDark ? "#21262D" : "#F8FAFC",
    inputBorder: isDark ? "#30363D" : "#CBD5E1",
  };

  const cardStyle = { background: css.card, border: `1px solid ${css.border}`, borderRadius: 12, padding: 20 };
  const inputStyle = { background: css.input, border: `1px solid ${css.inputBorder}`, color: css.text, borderRadius: 8, padding: "8px 12px", width: "100%", fontSize: 14, outline: "none" };

  // ─── LOGIN ────────────────────────────────────────────────────────────────
  if (!currentUser) {
    return <LoginPage theme={theme} setTheme={setTheme} onLogin={login} css={css} isDark={isDark} />;
  }

  const sharedProps = { theme, setTheme, css, cardStyle, inputStyle, isDark, employees, setEmployees, attendance, setAttendance, leaves, setLeaves, showToast, logout, currentUser };

  return (
    <div style={{ minHeight: "100vh", background: css.bg, color: css.text, fontFamily: "'DM Sans', 'Segoe UI', sans-serif" }}>
      {toast && (
        <div style={{ position: "fixed", top: 20, right: 20, zIndex: 9999, background: toast.type === "success" ? css.green : css.red, color: "#fff", padding: "12px 20px", borderRadius: 10, fontWeight: 600, fontSize: 14, boxShadow: "0 8px 32px rgba(0,0,0,0.3)", animation: "slideIn 0.3s ease" }}>
          {toast.type === "success" ? "✓ " : "✕ "}{toast.msg}
        </div>
      )}
      {currentUser.role === "admin" ? <AdminApp {...sharedProps} /> : <EmployeeApp {...sharedProps} />}
      <style>{`@keyframes slideIn{from{transform:translateX(100px);opacity:0}to{transform:translateX(0);opacity:1}} * { box-sizing: border-box; margin: 0; padding: 0; } ::-webkit-scrollbar{width:6px} ::-webkit-scrollbar-track{background:transparent} ::-webkit-scrollbar-thumb{background:#444;border-radius:3px}`}</style>
    </div>
  );
}

// ─── LOGIN PAGE ───────────────────────────────────────────────────────────────
function LoginPage({ theme, setTheme, onLogin, css, isDark }) {
  const [tab, setTab] = useState("admin");
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");
  const [loading, setLoading] = useState(false);

  const demos = {
    admin: { email: "admin@dapy.com", password: "admin123" },
    employee: { email: "rahul@dapy.com", password: "emp123" },
  };

  const fillDemo = () => { setEmail(demos[tab].email); setPassword(demos[tab].password); setError(""); };

  const handleLogin = () => {
    if (!email || !password) { setError("Please enter credentials"); return; }
    setLoading(true);
    setTimeout(() => {
      const ok = onLogin(email, password);
      if (!ok) setError("Invalid email or password");
      setLoading(false);
    }, 800);
  };

  return (
    <div style={{ minHeight: "100vh", display: "flex", alignItems: "center", justifyContent: "center", background: isDark ? "#0D1117" : "#F1F5F9", fontFamily: "'DM Sans','Segoe UI',sans-serif", padding: 20 }}>
      <div style={{ position: "fixed", top: 0, left: 0, right: 0, bottom: 0, overflow: "hidden", pointerEvents: "none" }}>
        <div style={{ position: "absolute", top: "-20%", left: "-10%", width: 600, height: 600, borderRadius: "50%", background: "radial-gradient(circle, rgba(59,130,246,0.15) 0%, transparent 70%)" }} />
        <div style={{ position: "absolute", bottom: "-20%", right: "-10%", width: 500, height: 500, borderRadius: "50%", background: "radial-gradient(circle, rgba(249,115,22,0.12) 0%, transparent 70%)" }} />
      </div>
      <div style={{ width: "100%", maxWidth: 440, position: "relative", zIndex: 1 }}>
        {/* Logo */}
        <div style={{ textAlign: "center", marginBottom: 32 }}>
          <div style={{ display: "inline-flex", alignItems: "center", gap: 12, marginBottom: 8 }}>
            <div style={{ width: 48, height: 48, borderRadius: 14, background: "linear-gradient(135deg, #3B82F6, #F97316)", display: "flex", alignItems: "center", justifyContent: "center" }}>
              <span style={{ color: "#fff", fontWeight: 900, fontSize: 22, letterSpacing: -1 }}>D</span>
            </div>
            <span style={{ fontSize: 32, fontWeight: 900, color: css.text, letterSpacing: -2 }}>dapy</span>
          </div>
          <p style={{ color: css.textMuted, fontSize: 14 }}>Enterprise CRM & HRMS Platform</p>
        </div>

        <div style={{ background: css.card, border: `1px solid ${css.border}`, borderRadius: 16, padding: 32, boxShadow: isDark ? "0 20px 60px rgba(0,0,0,0.5)" : "0 20px 60px rgba(0,0,0,0.1)" }}>
          {/* Role Tabs */}
          <div style={{ display: "flex", background: isDark ? "#21262D" : "#F1F5F9", borderRadius: 10, padding: 4, marginBottom: 28, gap: 4 }}>
            {["admin", "employee"].map(r => (
              <button key={r} onClick={() => { setTab(r); setEmail(""); setPassword(""); setError(""); }}
                style={{ flex: 1, padding: "8px 0", borderRadius: 8, border: "none", cursor: "pointer", fontWeight: 700, fontSize: 13, transition: "all 0.2s",
                  background: tab === r ? (r === "admin" ? "#3B82F6" : "#F97316") : "transparent",
                  color: tab === r ? "#fff" : css.textMuted }}>
                {r === "admin" ? "👔 Admin / HR" : "👤 Employee"}
              </button>
            ))}
          </div>

          <div style={{ marginBottom: 20 }}>
            <label style={{ fontSize: 12, fontWeight: 700, color: css.textMuted, textTransform: "uppercase", letterSpacing: 1, display: "block", marginBottom: 6 }}>Email Address</label>
            <input value={email} onChange={e => { setEmail(e.target.value); setError(""); }}
              placeholder={demos[tab].email} onKeyDown={e => e.key === "Enter" && handleLogin()}
              style={{ background: isDark ? "#21262D" : "#F8FAFC", border: `1px solid ${error ? "#EF4444" : css.border}`, color: css.text, borderRadius: 8, padding: "10px 14px", width: "100%", fontSize: 14, outline: "none" }} />
          </div>
          <div style={{ marginBottom: 8 }}>
            <label style={{ fontSize: 12, fontWeight: 700, color: css.textMuted, textTransform: "uppercase", letterSpacing: 1, display: "block", marginBottom: 6 }}>Password</label>
            <input type="password" value={password} onChange={e => { setPassword(e.target.value); setError(""); }}
              placeholder="••••••••" onKeyDown={e => e.key === "Enter" && handleLogin()}
              style={{ background: isDark ? "#21262D" : "#F8FAFC", border: `1px solid ${error ? "#EF4444" : css.border}`, color: css.text, borderRadius: 8, padding: "10px 14px", width: "100%", fontSize: 14, outline: "none" }} />
          </div>
          {error && <p style={{ color: "#EF4444", fontSize: 13, marginBottom: 12 }}>⚠ {error}</p>}

          <button onClick={fillDemo} style={{ width: "100%", padding: "8px", background: "transparent", border: `1px dashed ${css.border}`, color: css.textMuted, borderRadius: 8, cursor: "pointer", fontSize: 12, marginBottom: 16 }}>
            🪄 Fill Demo Credentials
          </button>

          <button onClick={handleLogin} disabled={loading}
            style={{ width: "100%", padding: "12px", background: tab === "admin" ? "linear-gradient(135deg, #3B82F6, #1D4ED8)" : "linear-gradient(135deg, #F97316, #EA580C)", border: "none", color: "#fff", borderRadius: 10, cursor: "pointer", fontWeight: 800, fontSize: 15, letterSpacing: 0.5, transition: "all 0.2s", opacity: loading ? 0.8 : 1 }}>
            {loading ? "Signing in..." : `Sign in as ${tab === "admin" ? "Admin" : "Employee"}`}
          </button>

          <div style={{ marginTop: 20, padding: 12, background: isDark ? "#21262D" : "#F8FAFC", borderRadius: 8 }}>
            <p style={{ fontSize: 11, color: css.textMuted, fontWeight: 600, marginBottom: 4 }}>DEMO ACCOUNTS</p>
            <p style={{ fontSize: 12, color: css.textMuted }}>Admin: admin@dapy.com / admin123</p>
            <p style={{ fontSize: 12, color: css.textMuted }}>Employee: rahul@dapy.com / emp123</p>
          </div>
        </div>

        <div style={{ textAlign: "center", marginTop: 16, display: "flex", justifyContent: "center", gap: 12 }}>
          <button onClick={() => setTheme(t => t === "dark" ? "light" : "dark")}
            style={{ background: "none", border: "none", cursor: "pointer", color: css.textMuted, fontSize: 12 }}>
            {isDark ? "☀ Light Mode" : "🌙 Dark Mode"}
          </button>
        </div>
      </div>
    </div>
  );
}

// ─── ADMIN APP ────────────────────────────────────────────────────────────────
function AdminApp(props) {
  const [activeTab, setActiveTab] = useState("dashboard");
  const [sidebarOpen, setSidebarOpen] = useState(true);
  const { css, isDark, logout, currentUser, setTheme, theme, showToast } = props;

  const navItems = [
    { id: "dashboard", label: "Dashboard", icon: "dashboard" },
    { id: "employees", label: "Employees", icon: "employees" },
    { id: "attendance", label: "Attendance", icon: "attendance" },
    { id: "payroll", label: "Payroll", icon: "payroll" },
    { id: "leaves", label: "Leave Mgmt", icon: "leave" },
    { id: "reports", label: "Reports", icon: "reports" },
    { id: "contacts", label: "Contacts/CRM", icon: "contacts" },
    { id: "settings", label: "Settings", icon: "settings" },
  ];

  return (
    <div style={{ display: "flex", minHeight: "100vh" }}>
      {/* Sidebar */}
      <div style={{ width: sidebarOpen ? 240 : 70, background: css.sidebar, transition: "width 0.3s ease", display: "flex", flexDirection: "column", position: "fixed", top: 0, left: 0, bottom: 0, zIndex: 100, borderRight: `1px solid ${isDark ? "#1F2937" : "#334155"}` }}>
        <div style={{ padding: "20px 16px", display: "flex", alignItems: "center", gap: 12, borderBottom: `1px solid ${isDark ? "#1F2937" : "#334155"}` }}>
          <div style={{ width: 36, height: 36, borderRadius: 10, background: "linear-gradient(135deg, #3B82F6, #F97316)", display: "flex", alignItems: "center", justifyContent: "center", flexShrink: 0 }}>
            <span style={{ color: "#fff", fontWeight: 900, fontSize: 18 }}>D</span>
          </div>
          {sidebarOpen && <span style={{ color: "#fff", fontWeight: 900, fontSize: 20, letterSpacing: -1 }}>DAPY</span>}
        </div>

        <nav style={{ flex: 1, padding: "12px 8px", overflow: "hidden auto" }}>
          {navItems.map(item => (
            <button key={item.id} onClick={() => setActiveTab(item.id)}
              style={{ width: "100%", display: "flex", alignItems: "center", gap: 12, padding: "10px 12px", borderRadius: 8, border: "none", cursor: "pointer", marginBottom: 2, transition: "all 0.2s", textAlign: "left",
                background: activeTab === item.id ? "rgba(59,130,246,0.2)" : "transparent",
                color: activeTab === item.id ? "#60A5FA" : "#94A3B8" }}>
              <div style={{ flexShrink: 0 }}><Icon name={item.icon} size={18} color={activeTab === item.id ? "#60A5FA" : "#94A3B8"} /></div>
              {sidebarOpen && <span style={{ fontSize: 13, fontWeight: activeTab === item.id ? 700 : 500, whiteSpace: "nowrap" }}>{item.label}</span>}
              {sidebarOpen && activeTab === item.id && <div style={{ marginLeft: "auto", width: 6, height: 6, borderRadius: "50%", background: "#3B82F6" }} />}
            </button>
          ))}
        </nav>

        <div style={{ padding: "12px 8px", borderTop: `1px solid ${isDark ? "#1F2937" : "#334155"}` }}>
          <div style={{ display: "flex", alignItems: "center", gap: 10, padding: "8px 12px", marginBottom: 4 }}>
            <div style={{ width: 32, height: 32, borderRadius: "50%", background: "linear-gradient(135deg, #3B82F6, #8B5CF6)", display: "flex", alignItems: "center", justifyContent: "center", flexShrink: 0 }}>
              <span style={{ color: "#fff", fontSize: 12, fontWeight: 700 }}>{currentUser.avatar}</span>
            </div>
            {sidebarOpen && <div><p style={{ color: "#E6EDF3", fontSize: 12, fontWeight: 700 }}>{currentUser.name}</p><p style={{ color: "#64748B", fontSize: 11 }}>Admin</p></div>}
          </div>
          <button onClick={logout} style={{ width: "100%", display: "flex", alignItems: "center", gap: 12, padding: "8px 12px", borderRadius: 8, border: "none", cursor: "pointer", background: "transparent", color: "#EF4444" }}>
            <Icon name="logout" size={16} color="#EF4444" />
            {sidebarOpen && <span style={{ fontSize: 13 }}>Logout</span>}
          </button>
        </div>
      </div>

      {/* Main Content */}
      <div style={{ flex: 1, marginLeft: sidebarOpen ? 240 : 70, display: "flex", flexDirection: "column", transition: "margin 0.3s ease" }}>
        {/* Topbar */}
        <div style={{ height: 60, background: css.card, borderBottom: `1px solid ${css.border}`, display: "flex", alignItems: "center", padding: "0 24px", gap: 16, position: "sticky", top: 0, zIndex: 50 }}>
          <button onClick={() => setSidebarOpen(v => !v)} style={{ background: "none", border: "none", cursor: "pointer", color: css.textMuted, padding: 4 }}>
            <Icon name="menu" size={20} />
          </button>
          <div style={{ flex: 1 }}>
            <h2 style={{ fontSize: 16, fontWeight: 700, color: css.text, textTransform: "capitalize" }}>{navItems.find(n => n.id === activeTab)?.label}</h2>
          </div>
          <div style={{ display: "flex", alignItems: "center", gap: 12 }}>
            <button onClick={() => setTheme(t => t === "dark" ? "light" : "dark")} style={{ background: "none", border: "none", cursor: "pointer", color: css.textMuted }}>
              <Icon name={isDark ? "sun" : "moon"} size={18} />
            </button>
            <div style={{ position: "relative" }}>
              <div style={{ width: 8, height: 8, borderRadius: "50%", background: "#EF4444", position: "absolute", top: -2, right: -2 }} />
              <Icon name="bell" size={18} color={css.textMuted} />
            </div>
            <div style={{ width: 34, height: 34, borderRadius: "50%", background: "linear-gradient(135deg, #3B82F6, #8B5CF6)", display: "flex", alignItems: "center", justifyContent: "center" }}>
              <span style={{ color: "#fff", fontSize: 12, fontWeight: 700 }}>{currentUser.avatar}</span>
            </div>
          </div>
        </div>

        {/* Page Content */}
        <div style={{ flex: 1, padding: 24, overflow: "auto" }}>
          {activeTab === "dashboard" && <AdminDashboard {...props} />}
          {activeTab === "employees" && <EmployeeManagement {...props} />}
          {activeTab === "attendance" && <AdminAttendance {...props} />}
          {activeTab === "payroll" && <PayrollManagement {...props} />}
          {activeTab === "leaves" && <LeaveManagement {...props} />}
          {activeTab === "reports" && <Reports {...props} />}
          {activeTab === "contacts" && <ContactsCRM {...props} />}
          {activeTab === "settings" && <Settings {...props} />}
        </div>
      </div>
    </div>
  );
}

// ─── ADMIN DASHBOARD ──────────────────────────────────────────────────────────
function AdminDashboard({ css, cardStyle, isDark, employees, attendance, leaves }) {
  const todayAtt = attendance.filter(a => a.date === today);
  const present = todayAtt.filter(a => a.status === "present" || a.status === "late").length;
  const absent = todayAtt.filter(a => a.status === "absent").length;
  const pendingLeaves = leaves.filter(l => l.status === "pending").length;

  const stats = [
    { label: "Total Employees", value: employees.length, icon: "employees", color: "#3B82F6", change: "+2 this month" },
    { label: "Present Today", value: present, icon: "check", color: "#10B981", change: `${Math.round(present / employees.length * 100)}% attendance` },
    { label: "Absent Today", value: absent, icon: "x", color: "#EF4444", change: `${employees.length - present - absent} on leave` },
    { label: "Pending Leaves", value: pendingLeaves, icon: "leave", color: "#F59E0B", change: "Need approval" },
  ];

  const attTrend = [
    { day: "Mon", present: 5, absent: 1 }, { day: "Tue", present: 6, absent: 0 },
    { day: "Wed", present: 4, absent: 2 }, { day: "Thu", present: 6, absent: 0 },
    { day: "Fri", present: 5, absent: 1 }, { day: "Sat", present: 0, absent: 0 },
  ];

  return (
    <div>
      <div style={{ marginBottom: 24 }}>
        <h1 style={{ fontSize: 22, fontWeight: 900, color: css.text, letterSpacing: -0.5 }}>Good Morning, Admin 👋</h1>
        <p style={{ color: css.textMuted, fontSize: 14, marginTop: 4 }}>{new Date().toLocaleDateString("en-IN", { weekday: "long", year: "numeric", month: "long", day: "numeric" })}</p>
      </div>

      {/* KPI Cards */}
      <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fit, minmax(200px, 1fr))", gap: 16, marginBottom: 24 }}>
        {stats.map((s, i) => (
          <div key={i} style={{ ...cardStyle, position: "relative", overflow: "hidden" }}>
            <div style={{ position: "absolute", top: -20, right: -20, width: 80, height: 80, borderRadius: "50%", background: s.color + "15" }} />
            <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start" }}>
              <div>
                <p style={{ fontSize: 12, color: css.textMuted, fontWeight: 600, textTransform: "uppercase", letterSpacing: 0.5 }}>{s.label}</p>
                <p style={{ fontSize: 32, fontWeight: 900, color: css.text, lineHeight: 1.2, marginTop: 4 }}>{s.value}</p>
                <p style={{ fontSize: 12, color: s.color, marginTop: 4, fontWeight: 600 }}>{s.change}</p>
              </div>
              <div style={{ width: 42, height: 42, borderRadius: 10, background: s.color + "20", display: "flex", alignItems: "center", justifyContent: "center" }}>
                <Icon name={s.icon} size={20} color={s.color} />
              </div>
            </div>
          </div>
        ))}
      </div>

      <div style={{ display: "grid", gridTemplateColumns: "2fr 1fr", gap: 16, marginBottom: 16 }}>
        {/* Revenue Chart */}
        <div style={cardStyle}>
          <h3 style={{ fontWeight: 700, fontSize: 14, marginBottom: 16, color: css.text }}>Monthly Revenue vs Target</h3>
          <ResponsiveContainer width="100%" height={220}>
            <AreaChart data={revenueData}>
              <defs>
                <linearGradient id="rev" x1="0" y1="0" x2="0" y2="1">
                  <stop offset="5%" stopColor="#3B82F6" stopOpacity={0.3}/>
                  <stop offset="95%" stopColor="#3B82F6" stopOpacity={0}/>
                </linearGradient>
              </defs>
              <CartesianGrid strokeDasharray="3 3" stroke={css.border} />
              <XAxis dataKey="month" tick={{ fill: css.textMuted, fontSize: 12 }} axisLine={false} tickLine={false} />
              <YAxis tick={{ fill: css.textMuted, fontSize: 11 }} axisLine={false} tickLine={false} tickFormatter={v => "₹" + (v/1000) + "K"} />
              <Tooltip formatter={(v) => "₹" + v.toLocaleString("en-IN")} contentStyle={{ background: css.card, border: `1px solid ${css.border}`, borderRadius: 8, color: css.text }} />
              <Area type="monotone" dataKey="revenue" stroke="#3B82F6" strokeWidth={2} fill="url(#rev)" name="Revenue" />
              <Line type="monotone" dataKey="target" stroke="#F97316" strokeWidth={2} strokeDasharray="5 5" dot={false} name="Target" />
            </AreaChart>
          </ResponsiveContainer>
        </div>

        {/* Dept Distribution */}
        <div style={cardStyle}>
          <h3 style={{ fontWeight: 700, fontSize: 14, marginBottom: 16, color: css.text }}>Team by Department</h3>
          <ResponsiveContainer width="100%" height={180}>
            <PieChart>
              <Pie data={deptData} cx="50%" cy="50%" innerRadius={50} outerRadius={80} paddingAngle={3} dataKey="value">
                {deptData.map((d, i) => <Cell key={i} fill={d.color} />)}
              </Pie>
              <Tooltip formatter={(v) => v + "%"} contentStyle={{ background: css.card, border: `1px solid ${css.border}`, borderRadius: 8, color: css.text }} />
            </PieChart>
          </ResponsiveContainer>
          <div style={{ display: "flex", flexWrap: "wrap", gap: 8 }}>
            {deptData.map(d => (
              <div key={d.name} style={{ display: "flex", alignItems: "center", gap: 4 }}>
                <div style={{ width: 8, height: 8, borderRadius: 2, background: d.color }} />
                <span style={{ fontSize: 11, color: css.textMuted }}>{d.name}</span>
              </div>
            ))}
          </div>
        </div>
      </div>

      {/* Attendance Trend + Recent Activity */}
      <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16 }}>
        <div style={cardStyle}>
          <h3 style={{ fontWeight: 700, fontSize: 14, marginBottom: 16, color: css.text }}>This Week Attendance</h3>
          <ResponsiveContainer width="100%" height={180}>
            <BarChart data={attTrend}>
              <CartesianGrid strokeDasharray="3 3" stroke={css.border} />
              <XAxis dataKey="day" tick={{ fill: css.textMuted, fontSize: 12 }} axisLine={false} tickLine={false} />
              <YAxis tick={{ fill: css.textMuted, fontSize: 12 }} axisLine={false} tickLine={false} />
              <Tooltip contentStyle={{ background: css.card, border: `1px solid ${css.border}`, borderRadius: 8, color: css.text }} />
              <Bar dataKey="present" fill="#10B981" radius={[4, 4, 0, 0]} name="Present" />
              <Bar dataKey="absent" fill="#EF4444" radius={[4, 4, 0, 0]} name="Absent" />
            </BarChart>
          </ResponsiveContainer>
        </div>

        <div style={cardStyle}>
          <h3 style={{ fontWeight: 700, fontSize: 14, marginBottom: 16, color: css.text }}>Recent Activity</h3>
          {[
            { text: "Amit Kumar applied for leave", time: "10 min ago", type: "leave", color: "#F59E0B" },
            { text: "Payroll processed for February", time: "2 hrs ago", type: "payroll", color: "#3B82F6" },
            { text: "Sneha Singh checked in", time: "3 hrs ago", type: "attendance", color: "#10B981" },
            { text: "New employee Kavya Nair added", time: "1 day ago", type: "employee", color: "#8B5CF6" },
            { text: "Monthly report generated", time: "2 days ago", type: "report", color: "#F97316" },
          ].map((a, i) => (
            <div key={i} style={{ display: "flex", alignItems: "center", gap: 12, padding: "8px 0", borderBottom: i < 4 ? `1px solid ${css.border}` : "none" }}>
              <div style={{ width: 8, height: 8, borderRadius: "50%", background: a.color, flexShrink: 0 }} />
              <p style={{ fontSize: 13, color: css.text, flex: 1 }}>{a.text}</p>
              <span style={{ fontSize: 11, color: css.textMuted, whiteSpace: "nowrap" }}>{a.time}</span>
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}

// ─── EMPLOYEE MANAGEMENT ──────────────────────────────────────────────────────
function EmployeeManagement({ css, cardStyle, inputStyle, isDark, employees, setEmployees, showToast }) {
  const [search, setSearch] = useState("");
  const [showAdd, setShowAdd] = useState(false);
  const [editEmp, setEditEmp] = useState(null);
  const [form, setForm] = useState({ name: "", email: "", phone: "", dept: "Engineering", role: "", salary: "", joinDate: today });

  const depts = ["Engineering", "HR", "Sales", "Marketing", "Finance", "Operations"];
  const filtered = employees.filter(e => e.name.toLowerCase().includes(search.toLowerCase()) || e.dept.toLowerCase().includes(search.toLowerCase()));

  const openAdd = () => { setForm({ name: "", email: "", phone: "", dept: "Engineering", role: "", salary: "", joinDate: today }); setEditEmp(null); setShowAdd(true); };
  const openEdit = (e) => { setForm({ name: e.name, email: e.email, phone: e.phone, dept: e.dept, role: e.role, salary: e.salary, joinDate: e.joinDate }); setEditEmp(e); setShowAdd(true); };

  const save = () => {
    if (!form.name || !form.email || !form.role) { showToast("Please fill all required fields", "error"); return; }
    if (editEmp) {
      setEmployees(prev => prev.map(e => e.id === editEmp.id ? { ...e, ...form, salary: Number(form.salary) } : e));
      showToast("Employee updated successfully");
    } else {
      const newEmp = { ...form, salary: Number(form.salary), id: "emp" + Date.now(), empId: "EMP0" + (employees.length + 1), status: "active", avatar: form.name.split(" ").map(w => w[0]).join("").slice(0, 2).toUpperCase() };
      setEmployees(prev => [...prev, newEmp]);
      showToast("Employee added successfully");
    }
    setShowAdd(false);
  };

  const remove = (id) => { setEmployees(prev => prev.filter(e => e.id !== id)); showToast("Employee removed"); };

  return (
    <div>
      <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 20 }}>
        <div>
          <h2 style={{ fontSize: 18, fontWeight: 800, color: css.text }}>Employee Management</h2>
          <p style={{ color: css.textMuted, fontSize: 13 }}>{employees.length} total employees</p>
        </div>
        <button onClick={openAdd} style={{ display: "flex", alignItems: "center", gap: 8, padding: "9px 18px", background: "linear-gradient(135deg, #3B82F6, #1D4ED8)", color: "#fff", border: "none", borderRadius: 10, cursor: "pointer", fontWeight: 700, fontSize: 13 }}>
          <Icon name="plus" size={16} color="#fff" /> Add Employee
        </button>
      </div>

      <div style={{ ...cardStyle, marginBottom: 16 }}>
        <input value={search} onChange={e => setSearch(e.target.value)} placeholder="🔍  Search employees by name or department..." style={{ ...inputStyle, maxWidth: 400 }} />
      </div>

      <div style={cardStyle}>
        <div style={{ overflowX: "auto" }}>
          <table style={{ width: "100%", borderCollapse: "collapse", fontSize: 13 }}>
            <thead>
              <tr style={{ borderBottom: `1px solid ${css.border}` }}>
                {["Employee", "Department", "Role", "Salary", "Join Date", "Status", "Actions"].map(h => (
                  <th key={h} style={{ padding: "10px 12px", textAlign: "left", color: css.textMuted, fontWeight: 700, fontSize: 11, textTransform: "uppercase", letterSpacing: 0.5, whiteSpace: "nowrap" }}>{h}</th>
                ))}
              </tr>
            </thead>
            <tbody>
              {filtered.map(emp => (
                <tr key={emp.id} style={{ borderBottom: `1px solid ${css.border}` }}>
                  <td style={{ padding: "12px" }}>
                    <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
                      <div style={{ width: 36, height: 36, borderRadius: "50%", background: `hsl(${emp.empId.slice(-1) * 40}, 65%, 50%)`, display: "flex", alignItems: "center", justifyContent: "center", flexShrink: 0 }}>
                        <span style={{ color: "#fff", fontSize: 12, fontWeight: 700 }}>{emp.avatar}</span>
                      </div>
                      <div>
                        <p style={{ color: css.text, fontWeight: 700 }}>{emp.name}</p>
                        <p style={{ color: css.textMuted, fontSize: 11 }}>{emp.empId} · {emp.email}</p>
                      </div>
                    </div>
                  </td>
                  <td style={{ padding: "12px", color: css.text }}><span style={{ background: css.border, padding: "3px 8px", borderRadius: 20, fontSize: 12 }}>{emp.dept}</span></td>
                  <td style={{ padding: "12px", color: css.textMuted }}>{emp.role}</td>
                  <td style={{ padding: "12px", color: css.text, fontWeight: 700 }}>{fmt(emp.salary)}</td>
                  <td style={{ padding: "12px", color: css.textMuted }}>{emp.joinDate}</td>
                  <td style={{ padding: "12px" }}><span style={{ padding: "4px 10px", borderRadius: 20, background: "#10B98120", color: "#10B981", fontSize: 12, fontWeight: 700 }}>Active</span></td>
                  <td style={{ padding: "12px" }}>
                    <div style={{ display: "flex", gap: 8 }}>
                      <button onClick={() => openEdit(emp)} style={{ padding: "5px 10px", background: "#3B82F620", color: "#3B82F6", border: "none", borderRadius: 6, cursor: "pointer", fontSize: 12 }}>Edit</button>
                      <button onClick={() => remove(emp.id)} style={{ padding: "5px 10px", background: "#EF444420", color: "#EF4444", border: "none", borderRadius: 6, cursor: "pointer", fontSize: 12 }}>Delete</button>
                    </div>
                  </td>
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      </div>

      {/* Modal */}
      {showAdd && (
        <div style={{ position: "fixed", inset: 0, background: "rgba(0,0,0,0.7)", zIndex: 1000, display: "flex", alignItems: "center", justifyContent: "center", padding: 20 }}>
          <div style={{ background: css.card, border: `1px solid ${css.border}`, borderRadius: 16, padding: 28, width: "100%", maxWidth: 520, maxHeight: "90vh", overflow: "auto" }}>
            <h3 style={{ fontSize: 16, fontWeight: 800, color: css.text, marginBottom: 20 }}>{editEmp ? "Edit Employee" : "Add New Employee"}</h3>
            <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16 }}>
              {[["Full Name *", "name", "text"], ["Email *", "email", "email"], ["Phone", "phone", "tel"], ["Role / Designation *", "role", "text"], ["Monthly Salary (₹)", "salary", "number"], ["Join Date", "joinDate", "date"]].map(([label, key, type]) => (
                <div key={key}>
                  <label style={{ fontSize: 12, fontWeight: 700, color: css.textMuted, display: "block", marginBottom: 4 }}>{label}</label>
                  <input type={type} value={form[key]} onChange={e => setForm(p => ({ ...p, [key]: e.target.value }))} style={inputStyle} />
                </div>
              ))}
              <div>
                <label style={{ fontSize: 12, fontWeight: 700, color: css.textMuted, display: "block", marginBottom: 4 }}>Department</label>
                <select value={form.dept} onChange={e => setForm(p => ({ ...p, dept: e.target.value }))} style={{ ...inputStyle, appearance: "none" }}>
                  {depts.map(d => <option key={d}>{d}</option>)}
                </select>
              </div>
            </div>
            <div style={{ display: "flex", gap: 12, marginTop: 24 }}>
              <button onClick={save} style={{ flex: 1, padding: "10px", background: "#3B82F6", color: "#fff", border: "none", borderRadius: 8, cursor: "pointer", fontWeight: 700 }}>
                {editEmp ? "Update" : "Add Employee"}
              </button>
              <button onClick={() => setShowAdd(false)} style={{ padding: "10px 20px", background: css.border, color: css.text, border: "none", borderRadius: 8, cursor: "pointer", fontWeight: 700 }}>
                Cancel
              </button>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}

// ─── ADMIN ATTENDANCE ─────────────────────────────────────────────────────────
function AdminAttendance({ css, cardStyle, isDark, employees, attendance, setAttendance }) {
  const [selDate, setSelDate] = useState(today);
  const [selEmp, setSelEmp] = useState("all");

  const filtered = attendance.filter(a => a.date === selDate && (selEmp === "all" || a.empId === selEmp));
  const getEmp = (id) => employees.find(e => e.id === id);

  const markStatus = (recId, status) => {
    setAttendance(prev => prev.map(a => a.id === recId ? { ...a, status, checkIn: status !== "absent" ? "09:00" : null, checkOut: status !== "absent" ? "18:00" : null } : a));
  };

  const attendanceRate = Math.round(attendance.filter(a => a.status === "present" || a.status === "late").length / attendance.length * 100);

  return (
    <div>
      <div style={{ display: "flex", gap: 12, marginBottom: 20, flexWrap: "wrap" }}>
        {[["Overall Rate", attendanceRate + "%", "#3B82F6"], ["Present Today", attendance.filter(a => a.date === today && (a.status === "present" || a.status === "late")).length, "#10B981"], ["Absent Today", attendance.filter(a => a.date === today && a.status === "absent").length, "#EF4444"], ["Late Today", attendance.filter(a => a.date === today && a.status === "late").length, "#F59E0B"]].map(([l, v, c], i) => (
          <div key={i} style={{ ...cardStyle, flex: "1 1 140px" }}>
            <p style={{ fontSize: 12, color: css.textMuted, fontWeight: 600 }}>{l}</p>
            <p style={{ fontSize: 28, fontWeight: 900, color: c }}>{v}</p>
          </div>
        ))}
      </div>

      <div style={{ ...cardStyle, marginBottom: 16, display: "flex", gap: 12, flexWrap: "wrap", alignItems: "center" }}>
        <div>
          <label style={{ fontSize: 12, color: css.textMuted, fontWeight: 600, display: "block", marginBottom: 4 }}>Date</label>
          <input type="date" value={selDate} onChange={e => setSelDate(e.target.value)} style={{ background: css.input, border: `1px solid ${css.border}`, color: css.text, borderRadius: 8, padding: "8px 12px", fontSize: 13 }} />
        </div>
        <div>
          <label style={{ fontSize: 12, color: css.textMuted, fontWeight: 600, display: "block", marginBottom: 4 }}>Employee</label>
          <select value={selEmp} onChange={e => setSelEmp(e.target.value)} style={{ background: css.input, border: `1px solid ${css.border}`, color: css.text, borderRadius: 8, padding: "8px 12px", fontSize: 13 }}>
            <option value="all">All Employees</option>
            {employees.map(e => <option key={e.id} value={e.id}>{e.name}</option>)}
          </select>
        </div>
      </div>

      <div style={cardStyle}>
        {filtered.length === 0 ? (
          <p style={{ color: css.textMuted, textAlign: "center", padding: 40 }}>No attendance records for this date.</p>
        ) : (
          <table style={{ width: "100%", borderCollapse: "collapse", fontSize: 13 }}>
            <thead>
              <tr style={{ borderBottom: `1px solid ${css.border}` }}>
                {["Employee", "Department", "Check In", "Check Out", "Status", "Action"].map(h => (
                  <th key={h} style={{ padding: "10px 12px", textAlign: "left", color: css.textMuted, fontWeight: 700, fontSize: 11, textTransform: "uppercase" }}>{h}</th>
                ))}
              </tr>
            </thead>
            <tbody>
              {filtered.map(rec => {
                const emp = getEmp(rec.empId);
                if (!emp) return null;
                return (
                  <tr key={rec.id} style={{ borderBottom: `1px solid ${css.border}` }}>
                    <td style={{ padding: "12px" }}>
                      <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
                        <div style={{ width: 32, height: 32, borderRadius: "50%", background: "#3B82F640", display: "flex", alignItems: "center", justifyContent: "center" }}>
                          <span style={{ fontSize: 11, fontWeight: 700, color: "#3B82F6" }}>{emp.avatar}</span>
                        </div>
                        <span style={{ color: css.text, fontWeight: 600 }}>{emp.name}</span>
                      </div>
                    </td>
                    <td style={{ padding: "12px", color: css.textMuted }}>{emp.dept}</td>
                    <td style={{ padding: "12px", color: css.text }}>{rec.checkIn || "—"}</td>
                    <td style={{ padding: "12px", color: css.text }}>{rec.checkOut || "—"}</td>
                    <td style={{ padding: "12px" }}>
                      <span style={{ padding: "4px 10px", borderRadius: 20, background: (statusColor[rec.status] || "#888") + "20", color: statusColor[rec.status] || "#888", fontSize: 12, fontWeight: 700, textTransform: "capitalize" }}>{rec.status}</span>
                    </td>
                    <td style={{ padding: "12px" }}>
                      <div style={{ display: "flex", gap: 4 }}>
                        {["present", "absent", "late"].map(s => (
                          <button key={s} onClick={() => markStatus(rec.id, s)}
                            style={{ padding: "3px 8px", background: rec.status === s ? (statusColor[s] + "30") : "transparent", color: statusColor[s], border: `1px solid ${statusColor[s]}40`, borderRadius: 6, cursor: "pointer", fontSize: 11, fontWeight: 600, textTransform: "capitalize" }}>
                            {s}
                          </button>
                        ))}
                      </div>
                    </td>
                  </tr>
                );
              })}
            </tbody>
          </table>
        )}
      </div>
    </div>
  );
}

// ─── PAYROLL MANAGEMENT ───────────────────────────────────────────────────────
function PayrollManagement({ css, cardStyle, isDark, employees, attendance, showToast }) {
  const [selMonth, setSelMonth] = useState("2025-03");
  const [processed, setProcessed] = useState(false);
  const [viewSlip, setViewSlip] = useState(null);

  const calcPayroll = (emp) => {
    const [yr, mo] = selMonth.split("-");
    const empAtt = attendance.filter(a => a.empId === emp.id && a.date.startsWith(selMonth));
    const workingDays = empAtt.length || 22;
    const presentDays = empAtt.filter(a => a.status === "present" || a.status === "late").length;
    const perDay = emp.salary / 22;
    const earned = Math.round(perDay * presentDays);
    const basic = Math.round(earned * 0.5);
    const hra = Math.round(earned * 0.2);
    const da = Math.round(earned * 0.1);
    const special = earned - basic - hra - da;
    const pf = Math.round(basic * 0.12);
    const esi = Math.round(earned * 0.0175);
    const tds = earned > 50000 ? Math.round(earned * 0.1) : 0;
    const deductions = pf + esi + tds;
    const net = earned - deductions;
    return { emp, workingDays, presentDays, basic, hra, da, special, pf, esi, tds, gross: earned, deductions, net };
  };

  const payrollData = employees.map(calcPayroll);
  const totalPayroll = payrollData.reduce((s, p) => s + p.net, 0);

  return (
    <div>
      <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 20, flexWrap: "wrap", gap: 12 }}>
        <div>
          <h2 style={{ fontSize: 18, fontWeight: 800, color: css.text }}>Payroll Management</h2>
          <p style={{ color: css.textMuted, fontSize: 13 }}>Total Payroll: <strong style={{ color: css.text }}>{fmt(totalPayroll)}</strong></p>
        </div>
        <div style={{ display: "flex", gap: 12, alignItems: "center" }}>
          <input type="month" value={selMonth} onChange={e => { setSelMonth(e.target.value); setProcessed(false); }}
            style={{ background: css.input, border: `1px solid ${css.border}`, color: css.text, borderRadius: 8, padding: "8px 12px", fontSize: 13 }} />
          <button onClick={() => { setProcessed(true); showToast("Payroll processed for " + selMonth); }}
            style={{ padding: "9px 18px", background: "linear-gradient(135deg, #10B981, #059669)", color: "#fff", border: "none", borderRadius: 10, cursor: "pointer", fontWeight: 700, fontSize: 13 }}>
            {processed ? "✓ Processed" : "Run Payroll"}
          </button>
        </div>
      </div>

      <div style={{ display: "grid", gridTemplateColumns: "repeat(3,1fr)", gap: 12, marginBottom: 20 }}>
        {[["Gross Payroll", fmt(payrollData.reduce((s, p) => s + p.gross, 0)), "#3B82F6"], ["Total Deductions", fmt(payrollData.reduce((s, p) => s + p.deductions, 0)), "#EF4444"], ["Net Payroll", fmt(totalPayroll), "#10B981"]].map(([l, v, c], i) => (
          <div key={i} style={cardStyle}>
            <p style={{ fontSize: 12, color: css.textMuted, fontWeight: 600 }}>{l}</p>
            <p style={{ fontSize: 22, fontWeight: 900, color: c, marginTop: 4 }}>{v}</p>
          </div>
        ))}
      </div>

      <div style={cardStyle}>
        <table style={{ width: "100%", borderCollapse: "collapse", fontSize: 13 }}>
          <thead>
            <tr style={{ borderBottom: `1px solid ${css.border}` }}>
              {["Employee", "Working Days", "Present", "Gross", "Deductions", "Net Pay", "Action"].map(h => (
                <th key={h} style={{ padding: "10px 12px", textAlign: "left", color: css.textMuted, fontWeight: 700, fontSize: 11, textTransform: "uppercase" }}>{h}</th>
              ))}
            </tr>
          </thead>
          <tbody>
            {payrollData.map(p => (
              <tr key={p.emp.id} style={{ borderBottom: `1px solid ${css.border}` }}>
                <td style={{ padding: "12px" }}>
                  <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
                    <div style={{ width: 32, height: 32, borderRadius: "50%", background: "#F9731620", display: "flex", alignItems: "center", justifyContent: "center" }}>
                      <span style={{ fontSize: 11, fontWeight: 700, color: "#F97316" }}>{p.emp.avatar}</span>
                    </div>
                    <div>
                      <p style={{ color: css.text, fontWeight: 700 }}>{p.emp.name}</p>
                      <p style={{ color: css.textMuted, fontSize: 11 }}>{p.emp.dept}</p>
                    </div>
                  </div>
                </td>
                <td style={{ padding: "12px", color: css.text }}>{p.workingDays}</td>
                <td style={{ padding: "12px", color: p.presentDays < p.workingDays * 0.8 ? "#EF4444" : "#10B981", fontWeight: 700 }}>{p.presentDays}</td>
                <td style={{ padding: "12px", color: css.text }}>{fmt(p.gross)}</td>
                <td style={{ padding: "12px", color: "#EF4444" }}>-{fmt(p.deductions)}</td>
                <td style={{ padding: "12px", color: "#10B981", fontWeight: 700, fontSize: 14 }}>{fmt(p.net)}</td>
                <td style={{ padding: "12px" }}>
                  <button onClick={() => setViewSlip(p)} style={{ padding: "5px 12px", background: "#3B82F620", color: "#3B82F6", border: "none", borderRadius: 6, cursor: "pointer", fontSize: 12, fontWeight: 700 }}>Payslip</button>
                </td>
              </tr>
            ))}
          </tbody>
        </table>
      </div>

      {/* Payslip Modal */}
      {viewSlip && (
        <div style={{ position: "fixed", inset: 0, background: "rgba(0,0,0,0.8)", zIndex: 1000, display: "flex", alignItems: "center", justifyContent: "center", padding: 20 }}>
          <div style={{ background: "#fff", borderRadius: 16, padding: 32, width: "100%", maxWidth: 480, color: "#1E293B" }}>
            <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 20, borderBottom: "2px solid #3B82F6", paddingBottom: 12 }}>
              <div>
                <h2 style={{ fontSize: 20, fontWeight: 900, color: "#3B82F6" }}>DAPY</h2>
                <p style={{ fontSize: 12, color: "#64748B" }}>Enterprise CRM & HRMS</p>
              </div>
              <div style={{ textAlign: "right" }}>
                <p style={{ fontWeight: 700, fontSize: 14 }}>PAYSLIP</p>
                <p style={{ fontSize: 12, color: "#64748B" }}>Month: {selMonth}</p>
              </div>
            </div>
            <div style={{ background: "#F8FAFC", padding: 12, borderRadius: 8, marginBottom: 16 }}>
              <p style={{ fontWeight: 700, fontSize: 15 }}>{viewSlip.emp.name}</p>
              <p style={{ fontSize: 13, color: "#64748B" }}>{viewSlip.emp.empId} · {viewSlip.emp.dept} · {viewSlip.emp.role}</p>
            </div>
            <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12, marginBottom: 16 }}>
              <div style={{ border: "1px solid #E2E8F0", borderRadius: 8, padding: 12 }}>
                <p style={{ fontWeight: 700, fontSize: 12, color: "#64748B", marginBottom: 8 }}>EARNINGS</p>
                {[["Basic", viewSlip.basic], ["HRA", viewSlip.hra], ["DA", viewSlip.da], ["Special", viewSlip.special]].map(([l, v]) => (
                  <div key={l} style={{ display: "flex", justifyContent: "space-between", marginBottom: 4 }}>
                    <span style={{ fontSize: 13, color: "#64748B" }}>{l}</span><span style={{ fontSize: 13, fontWeight: 600 }}>{fmt(v)}</span>
                  </div>
                ))}
                <div style={{ borderTop: "1px solid #E2E8F0", marginTop: 8, paddingTop: 8, display: "flex", justifyContent: "space-between" }}>
                  <span style={{ fontSize: 13, fontWeight: 700 }}>Gross</span><span style={{ fontSize: 13, fontWeight: 700, color: "#10B981" }}>{fmt(viewSlip.gross)}</span>
                </div>
              </div>
              <div style={{ border: "1px solid #E2E8F0", borderRadius: 8, padding: 12 }}>
                <p style={{ fontWeight: 700, fontSize: 12, color: "#64748B", marginBottom: 8 }}>DEDUCTIONS</p>
                {[["PF (12%)", viewSlip.pf], ["ESI (1.75%)", viewSlip.esi], ["TDS", viewSlip.tds]].map(([l, v]) => (
                  <div key={l} style={{ display: "flex", justifyContent: "space-between", marginBottom: 4 }}>
                    <span style={{ fontSize: 13, color: "#64748B" }}>{l}</span><span style={{ fontSize: 13, fontWeight: 600, color: "#EF4444" }}>{fmt(v)}</span>
                  </div>
                ))}
                <div style={{ borderTop: "1px solid #E2E8F0", marginTop: 8, paddingTop: 8, display: "flex", justifyContent: "space-between" }}>
                  <span style={{ fontSize: 13, fontWeight: 700 }}>Total</span><span style={{ fontSize: 13, fontWeight: 700, color: "#EF4444" }}>-{fmt(viewSlip.deductions)}</span>
                </div>
              </div>
            </div>
            <div style={{ background: "#3B82F6", color: "#fff", borderRadius: 10, padding: "14px 16px", display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 20 }}>
              <span style={{ fontWeight: 700 }}>NET PAY</span>
              <span style={{ fontSize: 22, fontWeight: 900 }}>{fmt(viewSlip.net)}</span>
            </div>
            <div style={{ display: "flex", gap: 12 }}>
              <button onClick={() => showToast && window.print()} style={{ flex: 1, padding: "9px", background: "#3B82F6", color: "#fff", border: "none", borderRadius: 8, cursor: "pointer", fontWeight: 700, fontSize: 13 }}>Download PDF</button>
              <button onClick={() => setViewSlip(null)} style={{ padding: "9px 20px", background: "#F1F5F9", color: "#1E293B", border: "none", borderRadius: 8, cursor: "pointer", fontWeight: 700 }}>Close</button>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}

// ─── LEAVE MANAGEMENT ─────────────────────────────────────────────────────────
function LeaveManagement({ css, cardStyle, isDark, leaves, setLeaves, showToast }) {
  const updateLeave = (id, status) => {
    setLeaves(prev => prev.map(l => l.id === id ? { ...l, status } : l));
    showToast(`Leave ${status}`);
  };

  const stats = { pending: leaves.filter(l => l.status === "pending").length, approved: leaves.filter(l => l.status === "approved").length, rejected: leaves.filter(l => l.status === "rejected").length };

  return (
    <div>
      <div style={{ display: "grid", gridTemplateColumns: "repeat(3,1fr)", gap: 12, marginBottom: 20 }}>
        {[["Pending", stats.pending, "#F59E0B"], ["Approved", stats.approved, "#10B981"], ["Rejected", stats.rejected, "#EF4444"]].map(([l, v, c]) => (
          <div key={l} style={cardStyle}><p style={{ fontSize: 12, color: css.textMuted, fontWeight: 600 }}>{l}</p><p style={{ fontSize: 28, fontWeight: 900, color: c }}>{v}</p></div>
        ))}
      </div>

      <div style={cardStyle}>
        <h3 style={{ fontWeight: 700, fontSize: 14, marginBottom: 16, color: css.text }}>All Leave Requests</h3>
        {leaves.length === 0 ? <p style={{ color: css.textMuted, textAlign: "center", padding: 40 }}>No leave requests.</p> : (
          leaves.map(l => (
            <div key={l.id} style={{ padding: "16px 0", borderBottom: `1px solid ${css.border}`, display: "flex", justifyContent: "space-between", alignItems: "center", flexWrap: "wrap", gap: 12 }}>
              <div>
                <div style={{ display: "flex", alignItems: "center", gap: 10, marginBottom: 6 }}>
                  <div style={{ width: 32, height: 32, borderRadius: "50%", background: "#3B82F620", display: "flex", alignItems: "center", justifyContent: "center" }}>
                    <span style={{ fontSize: 12, fontWeight: 700, color: "#3B82F6" }}>{l.empName.split(" ").map(w => w[0]).join("")}</span>
                  </div>
                  <div>
                    <p style={{ fontWeight: 700, color: css.text, fontSize: 14 }}>{l.empName}</p>
                    <p style={{ color: css.textMuted, fontSize: 12 }}>Applied: {l.appliedOn}</p>
                  </div>
                </div>
                <div style={{ display: "flex", gap: 8, flexWrap: "wrap" }}>
                  <span style={{ background: "#8B5CF620", color: "#8B5CF6", padding: "3px 8px", borderRadius: 20, fontSize: 12, fontWeight: 700 }}>{l.type}</span>
                  <span style={{ color: css.textMuted, fontSize: 12 }}>{l.from} → {l.to} ({l.days} day{l.days > 1 ? "s" : ""})</span>
                </div>
                <p style={{ color: css.textMuted, fontSize: 13, marginTop: 4 }}>"{l.reason}"</p>
              </div>
              <div style={{ display: "flex", flexDirection: "column", alignItems: "flex-end", gap: 8 }}>
                <span style={{ padding: "5px 12px", borderRadius: 20, background: (leaveStatusColor[l.status] || "#888") + "20", color: leaveStatusColor[l.status] || "#888", fontSize: 12, fontWeight: 700, textTransform: "capitalize" }}>{l.status}</span>
                {l.status === "pending" && (
                  <div style={{ display: "flex", gap: 8 }}>
                    <button onClick={() => updateLeave(l.id, "approved")} style={{ padding: "6px 14px", background: "#10B981", color: "#fff", border: "none", borderRadius: 6, cursor: "pointer", fontWeight: 700, fontSize: 12 }}>✓ Approve</button>
                    <button onClick={() => updateLeave(l.id, "rejected")} style={{ padding: "6px 14px", background: "#EF4444", color: "#fff", border: "none", borderRadius: 6, cursor: "pointer", fontWeight: 700, fontSize: 12 }}>✕ Reject</button>
                  </div>
                )}
              </div>
            </div>
          ))
        )}
      </div>
    </div>
  );
}

// ─── REPORTS ──────────────────────────────────────────────────────────────────
function Reports({ css, cardStyle, isDark, employees, attendance, leaves }) {
  const deptSalary = employees.reduce((acc, e) => {
    acc[e.dept] = (acc[e.dept] || 0) + e.salary;
    return acc;
  }, {});
  const deptData2 = Object.entries(deptSalary).map(([name, value]) => ({ name, value }));

  const monthlyAtt = [];
  for (let i = 5; i >= 0; i--) {
    const d = new Date(); d.setMonth(d.getMonth() - i);
    const mo = d.toISOString().slice(0, 7);
    const recs = attendance.filter(a => a.date.startsWith(mo));
    const pct = recs.length ? Math.round(recs.filter(a => a.status === "present" || a.status === "late").length / recs.length * 100) : 0;
    monthlyAtt.push({ month: d.toLocaleString("default", { month: "short" }), attendance: pct });
  }

  return (
    <div>
      <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16, marginBottom: 16 }}>
        <div style={cardStyle}>
          <h3 style={{ fontWeight: 700, fontSize: 14, marginBottom: 16, color: css.text }}>Revenue Trend</h3>
          <ResponsiveContainer width="100%" height={220}>
            <LineChart data={revenueData}>
              <CartesianGrid strokeDasharray="3 3" stroke={css.border} />
              <XAxis dataKey="month" tick={{ fill: css.textMuted, fontSize: 12 }} axisLine={false} tickLine={false} />
              <YAxis tick={{ fill: css.textMuted, fontSize: 11 }} axisLine={false} tickLine={false} tickFormatter={v => "₹" + (v / 1000) + "K"} />
              <Tooltip formatter={(v) => "₹" + v.toLocaleString("en-IN")} contentStyle={{ background: css.card, border: `1px solid ${css.border}`, borderRadius: 8, color: css.text }} />
              <Line type="monotone" dataKey="revenue" stroke="#3B82F6" strokeWidth={2} dot={{ fill: "#3B82F6", r: 4 }} name="Revenue" />
              <Line type="monotone" dataKey="target" stroke="#F97316" strokeWidth={2} strokeDasharray="4 4" dot={false} name="Target" />
            </LineChart>
          </ResponsiveContainer>
        </div>

        <div style={cardStyle}>
          <h3 style={{ fontWeight: 700, fontSize: 14, marginBottom: 16, color: css.text }}>Monthly Attendance %</h3>
          <ResponsiveContainer width="100%" height={220}>
            <BarChart data={monthlyAtt}>
              <CartesianGrid strokeDasharray="3 3" stroke={css.border} />
              <XAxis dataKey="month" tick={{ fill: css.textMuted, fontSize: 12 }} axisLine={false} tickLine={false} />
              <YAxis domain={[0, 100]} tick={{ fill: css.textMuted, fontSize: 12 }} axisLine={false} tickLine={false} tickFormatter={v => v + "%"} />
              <Tooltip formatter={v => v + "%"} contentStyle={{ background: css.card, border: `1px solid ${css.border}`, borderRadius: 8, color: css.text }} />
              <Bar dataKey="attendance" fill="#10B981" radius={[4, 4, 0, 0]} name="Attendance Rate" />
            </BarChart>
          </ResponsiveContainer>
        </div>
      </div>

      <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16 }}>
        <div style={cardStyle}>
          <h3 style={{ fontWeight: 700, fontSize: 14, marginBottom: 16, color: css.text }}>Salary by Department</h3>
          <ResponsiveContainer width="100%" height={200}>
            <BarChart data={deptData2} layout="vertical">
              <CartesianGrid strokeDasharray="3 3" stroke={css.border} />
              <XAxis type="number" tick={{ fill: css.textMuted, fontSize: 11 }} axisLine={false} tickLine={false} tickFormatter={v => "₹" + (v / 1000) + "K"} />
              <YAxis dataKey="name" type="category" tick={{ fill: css.textMuted, fontSize: 11 }} axisLine={false} tickLine={false} width={80} />
              <Tooltip formatter={v => fmt(v)} contentStyle={{ background: css.card, border: `1px solid ${css.border}`, borderRadius: 8, color: css.text }} />
              <Bar dataKey="value" fill="#8B5CF6" radius={[0, 4, 4, 0]} name="Total Salary" />
            </BarChart>
          </ResponsiveContainer>
        </div>

        <div style={cardStyle}>
          <h3 style={{ fontWeight: 700, fontSize: 14, marginBottom: 16, color: css.text }}>Leave Summary</h3>
          {["Engineering", "HR", "Sales", "Marketing", "Finance"].map((dept, i) => {
            const empIds = employees.filter(e => e.dept === dept).map(e => e.id);
            const deptLeaves = leaves.filter(l => empIds.includes(l.empId)).length;
            const pct = Math.round((deptLeaves / Math.max(leaves.length, 1)) * 100);
            return (
              <div key={dept} style={{ marginBottom: 12 }}>
                <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 4 }}>
                  <span style={{ fontSize: 13, color: css.text }}>{dept}</span>
                  <span style={{ fontSize: 13, color: css.textMuted }}>{deptLeaves} leave{deptLeaves !== 1 ? "s" : ""}</span>
                </div>
                <div style={{ height: 6, background: css.border, borderRadius: 3 }}>
                  <div style={{ width: pct + "%", height: "100%", background: ["#3B82F6", "#10B981", "#F97316", "#8B5CF6", "#F59E0B"][i], borderRadius: 3 }} />
                </div>
              </div>
            );
          })}
        </div>
      </div>
    </div>
  );
}

// ─── CONTACTS CRM ─────────────────────────────────────────────────────────────
function ContactsCRM({ css, cardStyle, inputStyle, showToast }) {
  const [contacts, setContacts] = useState([
    { id: 1, name: "Rajesh Gupta", company: "TechCorp India", email: "rajesh@techcorp.in", phone: "9811234567", stage: "Proposal", value: 250000, avatar: "RG" },
    { id: 2, name: "Meera Iyer", company: "StartupXYZ", email: "meera@startupxyz.com", phone: "9822345678", stage: "Qualified", value: 150000, avatar: "MI" },
    { id: 3, name: "Suresh Nambiar", company: "Enterprise Ltd", email: "suresh@enterprise.com", phone: "9833456789", stage: "Won", value: 500000, avatar: "SN" },
    { id: 4, name: "Anita Desai", company: "MidSize Co", email: "anita@midsize.com", phone: "9844567890", stage: "Lead", value: 80000, avatar: "AD" },
  ]);
  const [showAdd, setShowAdd] = useState(false);
  const [form, setForm] = useState({ name: "", company: "", email: "", phone: "", stage: "Lead", value: "" });
  const stages = ["Lead", "Qualified", "Proposal", "Negotiation", "Won", "Lost"];
  const stageColors = { Lead: "#64748B", Qualified: "#3B82F6", Proposal: "#8B5CF6", Negotiation: "#F59E0B", Won: "#10B981", Lost: "#EF4444" };

  const save = () => {
    if (!form.name || !form.email) { showToast("Fill required fields", "error"); return; }
    setContacts(p => [...p, { ...form, id: Date.now(), value: Number(form.value), avatar: form.name.split(" ").map(w => w[0]).join("").slice(0, 2).toUpperCase() }]);
    showToast("Contact added"); setShowAdd(false);
  };

  return (
    <div>
      <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 20 }}>
        <h2 style={{ fontSize: 18, fontWeight: 800, color: css.text }}>CRM Contacts & Pipeline</h2>
        <button onClick={() => setShowAdd(true)} style={{ display: "flex", alignItems: "center", gap: 8, padding: "9px 18px", background: "linear-gradient(135deg, #8B5CF6, #6D28D9)", color: "#fff", border: "none", borderRadius: 10, cursor: "pointer", fontWeight: 700, fontSize: 13 }}>
          <Icon name="plus" size={16} color="#fff" /> Add Contact
        </button>
      </div>

      {/* Pipeline Kanban */}
      <div style={{ display: "flex", gap: 12, marginBottom: 20, overflowX: "auto", paddingBottom: 8 }}>
        {stages.map(stage => {
          const stageContacts = contacts.filter(c => c.stage === stage);
          const totalValue = stageContacts.reduce((s, c) => s + c.value, 0);
          return (
            <div key={stage} style={{ minWidth: 200, flex: "0 0 200px" }}>
              <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 8, alignItems: "center" }}>
                <span style={{ fontSize: 12, fontWeight: 700, color: stageColors[stage], textTransform: "uppercase", letterSpacing: 0.5 }}>{stage}</span>
                <span style={{ fontSize: 11, color: css.textMuted }}>{stageContacts.length}</span>
              </div>
              <div style={{ minHeight: 100 }}>
                {stageContacts.map(c => (
                  <div key={c.id} style={{ ...cardStyle, padding: 12, marginBottom: 8 }}>
                    <div style={{ display: "flex", alignItems: "center", gap: 8, marginBottom: 6 }}>
                      <div style={{ width: 28, height: 28, borderRadius: "50%", background: stageColors[stage] + "30", display: "flex", alignItems: "center", justifyContent: "center" }}>
                        <span style={{ fontSize: 10, fontWeight: 700, color: stageColors[stage] }}>{c.avatar}</span>
                      </div>
                      <div>
                        <p style={{ fontSize: 13, fontWeight: 700, color: css.text }}>{c.name}</p>
                        <p style={{ fontSize: 11, color: css.textMuted }}>{c.company}</p>
                      </div>
                    </div>
                    <p style={{ fontSize: 13, fontWeight: 700, color: "#10B981" }}>{fmt(c.value)}</p>
                  </div>
                ))}
              </div>
              {totalValue > 0 && <p style={{ fontSize: 12, color: css.textMuted, textAlign: "center", marginTop: 4 }}>Total: {fmt(totalValue)}</p>}
            </div>
          );
        })}
      </div>

      {showAdd && (
        <div style={{ position: "fixed", inset: 0, background: "rgba(0,0,0,0.7)", zIndex: 1000, display: "flex", alignItems: "center", justifyContent: "center", padding: 20 }}>
          <div style={{ background: css.card, border: `1px solid ${css.border}`, borderRadius: 16, padding: 28, width: "100%", maxWidth: 480 }}>
            <h3 style={{ fontSize: 16, fontWeight: 800, color: css.text, marginBottom: 20 }}>Add New Contact</h3>
            <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 14 }}>
              {[["Name *", "name", "text"], ["Company", "company", "text"], ["Email *", "email", "email"], ["Phone", "phone", "tel"], ["Deal Value (₹)", "value", "number"]].map(([l, k, t]) => (
                <div key={k}><label style={{ fontSize: 12, fontWeight: 700, color: css.textMuted, display: "block", marginBottom: 4 }}>{l}</label>
                  <input type={t} value={form[k]} onChange={e => setForm(p => ({ ...p, [k]: e.target.value }))} style={inputStyle} /></div>
              ))}
              <div><label style={{ fontSize: 12, fontWeight: 700, color: css.textMuted, display: "block", marginBottom: 4 }}>Stage</label>
                <select value={form.stage} onChange={e => setForm(p => ({ ...p, stage: e.target.value }))} style={{ ...inputStyle, appearance: "none" }}>
                  {stages.map(s => <option key={s}>{s}</option>)}</select></div>
            </div>
            <div style={{ display: "flex", gap: 12, marginTop: 20 }}>
              <button onClick={save} style={{ flex: 1, padding: "10px", background: "#8B5CF6", color: "#fff", border: "none", borderRadius: 8, cursor: "pointer", fontWeight: 700 }}>Add Contact</button>
              <button onClick={() => setShowAdd(false)} style={{ padding: "10px 20px", background: css.border, color: css.text, border: "none", borderRadius: 8, cursor: "pointer", fontWeight: 700 }}>Cancel</button>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}

// ─── SETTINGS ─────────────────────────────────────────────────────────────────
function Settings({ css, cardStyle, isDark, theme, setTheme, showToast }) {
  const [company, setCompany] = useState({ name: "DAPY Enterprise", email: "hr@dapy.com", phone: "1800-DAPY-CRM", address: "Mumbai, Maharashtra, India", gstin: "27AABCU9603R1ZX", currency: "INR" });
  const [notifs, setNotifs] = useState({ leaveRequest: true, attendanceAlert: true, payrollReminder: true, weeklyReport: false });

  return (
    <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16 }}>
      <div style={cardStyle}>
        <h3 style={{ fontWeight: 700, fontSize: 14, marginBottom: 16, color: css.text }}>Company Profile</h3>
        {Object.entries(company).map(([k, v]) => (
          <div key={k} style={{ marginBottom: 14 }}>
            <label style={{ fontSize: 11, fontWeight: 700, color: css.textMuted, textTransform: "uppercase", letterSpacing: 0.5, display: "block", marginBottom: 4 }}>{k.replace(/([A-Z])/g, " $1").toUpperCase()}</label>
            <input value={v} onChange={e => setCompany(p => ({ ...p, [k]: e.target.value }))}
              style={{ background: css.input, border: `1px solid ${css.border}`, color: css.text, borderRadius: 8, padding: "8px 12px", width: "100%", fontSize: 13 }} />
          </div>
        ))}
        <button onClick={() => showToast("Company profile saved")} style={{ padding: "9px 20px", background: "#3B82F6", color: "#fff", border: "none", borderRadius: 8, cursor: "pointer", fontWeight: 700, fontSize: 13 }}>Save Profile</button>
      </div>

      <div>
        <div style={{ ...cardStyle, marginBottom: 16 }}>
          <h3 style={{ fontWeight: 700, fontSize: 14, marginBottom: 16, color: css.text }}>Appearance</h3>
          <div style={{ display: "flex", gap: 12 }}>
            {["dark", "light"].map(t => (
              <button key={t} onClick={() => setTheme(t)}
                style={{ flex: 1, padding: "12px", border: `2px solid ${theme === t ? "#3B82F6" : css.border}`, borderRadius: 10, background: t === "dark" ? "#0D1117" : "#F1F5F9", cursor: "pointer", color: t === "dark" ? "#fff" : "#1E293B", fontWeight: 700, fontSize: 13 }}>
                {t === "dark" ? "🌙 Dark" : "☀ Light"}
              </button>
            ))}
          </div>
        </div>

        <div style={cardStyle}>
          <h3 style={{ fontWeight: 700, fontSize: 14, marginBottom: 16, color: css.text }}>Notifications</h3>
          {Object.entries(notifs).map(([k, v]) => (
            <div key={k} style={{ display: "flex", justifyContent: "space-between", alignItems: "center", padding: "10px 0", borderBottom: `1px solid ${css.border}` }}>
              <span style={{ fontSize: 13, color: css.text }}>{k.replace(/([A-Z])/g, " $1")}</span>
              <button onClick={() => setNotifs(p => ({ ...p, [k]: !p[k] }))}
                style={{ width: 44, height: 24, borderRadius: 12, border: "none", cursor: "pointer", transition: "background 0.3s", background: v ? "#3B82F6" : css.border, position: "relative" }}>
                <div style={{ width: 18, height: 18, borderRadius: "50%", background: "#fff", position: "absolute", top: 3, left: v ? 23 : 3, transition: "left 0.3s" }} />
              </button>
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}

// ─── EMPLOYEE APP ─────────────────────────────────────────────────────────────
function EmployeeApp(props) {
  const [activeTab, setActiveTab] = useState("home");
  const { css, isDark, logout, currentUser, setTheme, showToast } = props;
  const emp = props.employees.find(e => e.id === currentUser.id) || props.employees[0];

  const navItems = [
    { id: "home", label: "Home", icon: "home" },
    { id: "attendance", label: "Attendance", icon: "attendance" },
    { id: "leave", label: "Leave", icon: "leave" },
    { id: "payslip", label: "Payslip", icon: "payroll" },
    { id: "profile", label: "Profile", icon: "user" },
  ];

  return (
    <div style={{ minHeight: "100vh", display: "flex", flexDirection: "column" }}>
      {/* Header */}
      <div style={{ background: css.card, borderBottom: `1px solid ${css.border}`, padding: "0 20px", height: 60, display: "flex", alignItems: "center", justifyContent: "space-between", position: "sticky", top: 0, zIndex: 50 }}>
        <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
          <div style={{ width: 32, height: 32, borderRadius: 8, background: "linear-gradient(135deg, #3B82F6, #F97316)", display: "flex", alignItems: "center", justifyContent: "center" }}>
            <span style={{ color: "#fff", fontWeight: 900, fontSize: 16 }}>D</span>
          </div>
          <span style={{ fontWeight: 900, fontSize: 18, color: css.text, letterSpacing: -0.5 }}>DAPY</span>
        </div>
        <div style={{ display: "flex", alignItems: "center", gap: 12 }}>
          <button onClick={() => setTheme(t => t === "dark" ? "light" : "dark")} style={{ background: "none", border: "none", cursor: "pointer", color: css.textMuted }}>
            <Icon name={isDark ? "sun" : "moon"} size={18} />
          </button>
          <button onClick={logout} style={{ background: "#EF444420", border: "none", cursor: "pointer", color: "#EF4444", padding: "5px 10px", borderRadius: 8, fontSize: 12, fontWeight: 700 }}>Logout</button>
        </div>
      </div>

      {/* Content */}
      <div style={{ flex: 1, padding: 20, overflow: "auto", paddingBottom: 80 }}>
        {activeTab === "home" && <EmpHome {...props} emp={emp} />}
        {activeTab === "attendance" && <EmpAttendance {...props} emp={emp} />}
        {activeTab === "leave" && <EmpLeave {...props} emp={emp} />}
        {activeTab === "payslip" && <EmpPayslip {...props} emp={emp} />}
        {activeTab === "profile" && <EmpProfile {...props} emp={emp} />}
      </div>

      {/* Bottom Nav */}
      <div style={{ position: "fixed", bottom: 0, left: 0, right: 0, background: css.card, borderTop: `1px solid ${css.border}`, display: "flex", zIndex: 50 }}>
        {navItems.map(item => (
          <button key={item.id} onClick={() => setActiveTab(item.id)}
            style={{ flex: 1, padding: "10px 0", border: "none", cursor: "pointer", display: "flex", flexDirection: "column", alignItems: "center", gap: 3, transition: "all 0.2s",
              background: activeTab === item.id ? (isDark ? "#1F2937" : "#EFF6FF") : "transparent",
              color: activeTab === item.id ? "#3B82F6" : css.textMuted }}>
            <Icon name={item.icon} size={18} color={activeTab === item.id ? "#3B82F6" : css.textMuted} />
            <span style={{ fontSize: 10, fontWeight: activeTab === item.id ? 700 : 500 }}>{item.label}</span>
          </button>
        ))}
      </div>
    </div>
  );
}

// ─── EMPLOYEE HOME ────────────────────────────────────────────────────────────
function EmpHome({ css, cardStyle, isDark, emp, attendance, leaves }) {
  const myAtt = attendance.filter(a => a.empId === emp?.id);
  const thisMonth = new Date().toISOString().slice(0, 7);
  const monthAtt = myAtt.filter(a => a.date.startsWith(thisMonth));
  const presentDays = monthAtt.filter(a => a.status === "present" || a.status === "late").length;
  const myLeaves = leaves.filter(l => l.empId === emp?.id);

  const todayRec = myAtt.find(a => a.date === today);

  return (
    <div>
      {/* Welcome */}
      <div style={{ background: "linear-gradient(135deg, #1E40AF, #3B82F6)", borderRadius: 16, padding: 20, marginBottom: 20, color: "#fff" }}>
        <p style={{ fontSize: 13, opacity: 0.8, marginBottom: 4 }}>Welcome back,</p>
        <h2 style={{ fontSize: 22, fontWeight: 900, letterSpacing: -0.5, marginBottom: 4 }}>{emp?.name || "Employee"} 👋</h2>
        <p style={{ fontSize: 13, opacity: 0.8 }}>{emp?.role} · {emp?.dept}</p>
        <div style={{ marginTop: 12, display: "flex", gap: 16 }}>
          <div>
            <p style={{ fontSize: 24, fontWeight: 900 }}>{presentDays}</p>
            <p style={{ fontSize: 11, opacity: 0.8 }}>Days Present</p>
          </div>
          <div style={{ width: 1, background: "rgba(255,255,255,0.3)" }} />
          <div>
            <p style={{ fontSize: 24, fontWeight: 900 }}>{myLeaves.filter(l => l.status === "approved").length}</p>
            <p style={{ fontSize: 11, opacity: 0.8 }}>Leaves Taken</p>
          </div>
          <div style={{ width: 1, background: "rgba(255,255,255,0.3)" }} />
          <div>
            <p style={{ fontSize: 24, fontWeight: 900 }}>{emp ? fmt(emp.salary) : "—"}</p>
            <p style={{ fontSize: 11, opacity: 0.8 }}>Monthly Salary</p>
          </div>
        </div>
      </div>

      {/* Today Status */}
      <div style={{ ...cardStyle, marginBottom: 16 }}>
        <p style={{ fontSize: 12, fontWeight: 700, color: css.textMuted, textTransform: "uppercase", letterSpacing: 0.5, marginBottom: 10 }}>Today's Status</p>
        {todayRec ? (
          <div style={{ display: "flex", alignItems: "center", gap: 12 }}>
            <div style={{ width: 10, height: 10, borderRadius: "50%", background: statusColor[todayRec.status] }} />
            <span style={{ color: css.text, fontWeight: 700, textTransform: "capitalize", fontSize: 15 }}>{todayRec.status}</span>
            {todayRec.checkIn && <span style={{ color: css.textMuted, fontSize: 13 }}>In: {todayRec.checkIn} | Out: {todayRec.checkOut || "—"}</span>}
          </div>
        ) : (
          <p style={{ color: css.textMuted, fontSize: 13 }}>No attendance record for today yet.</p>
        )}
      </div>

      {/* Quick Actions */}
      <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12, marginBottom: 16 }}>
        {[{ label: "View Payslip", color: "#3B82F6", icon: "payroll" }, { label: "Apply Leave", color: "#F97316", icon: "leave" }, { label: "My Attendance", color: "#10B981", icon: "attendance" }, { label: "My Profile", color: "#8B5CF6", icon: "user" }].map(a => (
          <div key={a.label} style={{ ...cardStyle, display: "flex", alignItems: "center", gap: 12, cursor: "pointer" }}>
            <div style={{ width: 40, height: 40, borderRadius: 10, background: a.color + "20", display: "flex", alignItems: "center", justifyContent: "center", flexShrink: 0 }}>
              <Icon name={a.icon} size={20} color={a.color} />
            </div>
            <span style={{ fontSize: 13, fontWeight: 700, color: css.text }}>{a.label}</span>
          </div>
        ))}
      </div>

      {/* Recent leaves */}
      {myLeaves.length > 0 && (
        <div style={cardStyle}>
          <h3 style={{ fontWeight: 700, fontSize: 14, marginBottom: 12, color: css.text }}>Recent Leave Requests</h3>
          {myLeaves.slice(-3).reverse().map(l => (
            <div key={l.id} style={{ display: "flex", justifyContent: "space-between", padding: "8px 0", borderBottom: `1px solid ${css.border}` }}>
              <div><p style={{ fontSize: 13, color: css.text, fontWeight: 600 }}>{l.type} Leave</p><p style={{ fontSize: 12, color: css.textMuted }}>{l.from} - {l.to}</p></div>
              <span style={{ padding: "4px 10px", borderRadius: 20, background: (leaveStatusColor[l.status] || "#888") + "20", color: leaveStatusColor[l.status] || "#888", fontSize: 12, fontWeight: 700, height: "fit-content", textTransform: "capitalize" }}>{l.status}</span>
            </div>
          ))}
        </div>
      )}
    </div>
  );
}

// ─── EMPLOYEE ATTENDANCE ──────────────────────────────────────────────────────
function EmpAttendance({ css, cardStyle, isDark, emp, attendance, setAttendance, showToast }) {
  const [checkedIn, setCheckedIn] = useState(false);
  const [checkInTime, setCheckInTime] = useState(null);

  const myAtt = attendance.filter(a => a.empId === emp?.id).slice(-20).reverse();
  const todayRec = attendance.find(a => a.empId === emp?.id && a.date === today);

  const handleCheckIn = () => {
    const now = new Date().toLocaleTimeString("en-IN", { hour: "2-digit", minute: "2-digit", hour12: false });
    if (!checkedIn) {
      setCheckedIn(true); setCheckInTime(now);
      const existing = attendance.find(a => a.empId === emp?.id && a.date === today);
      if (existing) {
        setAttendance(prev => prev.map(a => a.id === existing.id ? { ...a, status: "present", checkIn: now } : a));
      } else {
        setAttendance(prev => [...prev, { id: `${emp?.id}-${today}`, empId: emp?.id, date: today, status: "present", checkIn: now, checkOut: null }]);
      }
      showToast("Checked in at " + now);
    } else {
      setAttendance(prev => prev.map(a => a.empId === emp?.id && a.date === today ? { ...a, checkOut: now } : a));
      showToast("Checked out at " + now);
      setCheckedIn(false);
    }
  };

  const thisMonth = new Date().toISOString().slice(0, 7);
  const monthAtt = attendance.filter(a => a.empId === emp?.id && a.date.startsWith(thisMonth));
  const presentCount = monthAtt.filter(a => a.status === "present" || a.status === "late").length;
  const absentCount = monthAtt.filter(a => a.status === "absent").length;
  const lateCount = monthAtt.filter(a => a.status === "late").length;

  return (
    <div>
      <h2 style={{ fontSize: 18, fontWeight: 800, color: css.text, marginBottom: 4 }}>Attendance</h2>
      <p style={{ color: css.textMuted, fontSize: 13, marginBottom: 20 }}>{new Date().toLocaleDateString("en-IN", { weekday: "long", year: "numeric", month: "long", day: "numeric" })}</p>

      {/* Check In/Out Button */}
      <div style={{ ...cardStyle, textAlign: "center", padding: 32, marginBottom: 20 }}>
        <div style={{ width: 100, height: 100, borderRadius: "50%", border: `4px solid ${checkedIn ? "#10B981" : "#3B82F6"}`, margin: "0 auto 20px", display: "flex", alignItems: "center", justifyContent: "center", cursor: "pointer", background: (checkedIn ? "#10B981" : "#3B82F6") + "15", transition: "all 0.3s" }} onClick={handleCheckIn}>
          <div>
            <Icon name="clock" size={32} color={checkedIn ? "#10B981" : "#3B82F6"} />
          </div>
        </div>
        <p style={{ fontSize: 14, color: css.textMuted, marginBottom: 12 }}>
          {todayRec ? `Status: ${todayRec.status} | In: ${todayRec.checkIn || "—"} | Out: ${todayRec.checkOut || "—"}` : "Not checked in today"}
        </p>
        <button onClick={handleCheckIn}
          style={{ padding: "12px 32px", background: checkedIn ? "linear-gradient(135deg, #10B981, #059669)" : "linear-gradient(135deg, #3B82F6, #1D4ED8)", color: "#fff", border: "none", borderRadius: 12, cursor: "pointer", fontWeight: 800, fontSize: 15, transition: "all 0.3s" }}>
          {checkedIn ? "✓ Check Out" : "→ Check In"}
        </button>
        {checkInTime && <p style={{ color: css.textMuted, fontSize: 13, marginTop: 8 }}>Checked in at: {checkInTime}</p>}
      </div>

      {/* Monthly Summary */}
      <div style={{ display: "grid", gridTemplateColumns: "repeat(3,1fr)", gap: 12, marginBottom: 20 }}>
        {[["Present", presentCount, "#10B981"], ["Absent", absentCount, "#EF4444"], ["Late", lateCount, "#F59E0B"]].map(([l, v, c]) => (
          <div key={l} style={cardStyle}>
            <p style={{ fontSize: 11, color: css.textMuted, fontWeight: 700 }}>{l}</p>
            <p style={{ fontSize: 28, fontWeight: 900, color: c }}>{v}</p>
          </div>
        ))}
      </div>

      {/* History */}
      <div style={cardStyle}>
        <h3 style={{ fontWeight: 700, fontSize: 14, marginBottom: 14, color: css.text }}>Recent Attendance</h3>
        {myAtt.slice(0, 15).map(rec => (
          <div key={rec.id} style={{ display: "flex", justifyContent: "space-between", alignItems: "center", padding: "8px 0", borderBottom: `1px solid ${css.border}` }}>
            <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
              <div style={{ width: 8, height: 8, borderRadius: "50%", background: statusColor[rec.status] || "#888" }} />
              <span style={{ fontSize: 13, color: css.text }}>{rec.date}</span>
            </div>
            <div style={{ display: "flex", gap: 12, alignItems: "center" }}>
              {rec.checkIn && <span style={{ fontSize: 12, color: css.textMuted }}>{rec.checkIn} - {rec.checkOut || "—"}</span>}
              <span style={{ padding: "3px 8px", borderRadius: 20, background: (statusColor[rec.status] || "#888") + "20", color: statusColor[rec.status] || "#888", fontSize: 12, fontWeight: 700, textTransform: "capitalize" }}>{rec.status}</span>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}

// ─── EMPLOYEE LEAVE ───────────────────────────────────────────────────────────
function EmpLeave({ css, cardStyle, inputStyle, emp, leaves, setLeaves, showToast }) {
  const [showForm, setShowForm] = useState(false);
  const [form, setForm] = useState({ type: "Casual", from: today, to: today, reason: "" });
  const myLeaves = leaves.filter(l => l.empId === emp?.id);

  const applyLeave = () => {
    if (!form.reason) { showToast("Please add a reason", "error"); return; }
    const from = new Date(form.from), to = new Date(form.to);
    if (to < from) { showToast("End date must be after start date", "error"); return; }
    const days = Math.round((to - from) / (1000 * 60 * 60 * 24)) + 1;
    setLeaves(prev => [...prev, { id: "L" + Date.now(), empId: emp?.id, empName: emp?.name, ...form, days, status: "pending", appliedOn: today }]);
    showToast("Leave application submitted!"); setShowForm(false);
    setForm({ type: "Casual", from: today, to: today, reason: "" });
  };

  const leaveBalance = { Casual: 12 - myLeaves.filter(l => l.type === "Casual" && l.status === "approved").reduce((s, l) => s + l.days, 0), Sick: 10 - myLeaves.filter(l => l.type === "Sick" && l.status === "approved").reduce((s, l) => s + l.days, 0), Earned: 15 - myLeaves.filter(l => l.type === "Earned" && l.status === "approved").reduce((s, l) => s + l.days, 0) };

  return (
    <div>
      <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 20 }}>
        <h2 style={{ fontSize: 18, fontWeight: 800, color: css.text }}>Leave Management</h2>
        <button onClick={() => setShowForm(v => !v)} style={{ padding: "9px 16px", background: "linear-gradient(135deg, #F97316, #EA580C)", color: "#fff", border: "none", borderRadius: 10, cursor: "pointer", fontWeight: 700, fontSize: 13 }}>
          + Apply Leave
        </button>
      </div>

      {/* Leave Balance */}
      <div style={{ display: "grid", gridTemplateColumns: "repeat(3,1fr)", gap: 12, marginBottom: 20 }}>
        {Object.entries(leaveBalance).map(([type, bal]) => (
          <div key={type} style={cardStyle}>
            <p style={{ fontSize: 11, color: css.textMuted, fontWeight: 700 }}>{type}</p>
            <p style={{ fontSize: 28, fontWeight: 900, color: bal > 5 ? "#10B981" : bal > 2 ? "#F59E0B" : "#EF4444" }}>{bal}</p>
            <p style={{ fontSize: 11, color: css.textMuted }}>days left</p>
          </div>
        ))}
      </div>

      {/* Apply Form */}
      {showForm && (
        <div style={{ ...cardStyle, marginBottom: 20, border: `1px solid #F97316` }}>
          <h3 style={{ fontWeight: 700, fontSize: 14, marginBottom: 16, color: css.text }}>Apply for Leave</h3>
          <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 14 }}>
            <div><label style={{ fontSize: 12, fontWeight: 700, color: css.textMuted, display: "block", marginBottom: 4 }}>Leave Type</label>
              <select value={form.type} onChange={e => setForm(p => ({ ...p, type: e.target.value }))} style={{ ...inputStyle, appearance: "none" }}>
                {["Casual", "Sick", "Earned", "Unpaid"].map(t => <option key={t}>{t}</option>)}
              </select></div>
            <div><label style={{ fontSize: 12, fontWeight: 700, color: css.textMuted, display: "block", marginBottom: 4 }}>From Date</label>
              <input type="date" value={form.from} onChange={e => setForm(p => ({ ...p, from: e.target.value }))} style={inputStyle} /></div>
            <div><label style={{ fontSize: 12, fontWeight: 700, color: css.textMuted, display: "block", marginBottom: 4 }}>To Date</label>
              <input type="date" value={form.to} onChange={e => setForm(p => ({ ...p, to: e.target.value }))} style={inputStyle} /></div>
            <div style={{ gridColumn: "span 2" }}><label style={{ fontSize: 12, fontWeight: 700, color: css.textMuted, display: "block", marginBottom: 4 }}>Reason *</label>
              <textarea value={form.reason} onChange={e => setForm(p => ({ ...p, reason: e.target.value }))} rows={2} placeholder="Reason for leave..." style={{ ...inputStyle, resize: "vertical" }} /></div>
          </div>
          <div style={{ display: "flex", gap: 12, marginTop: 14 }}>
            <button onClick={applyLeave} style={{ flex: 1, padding: "10px", background: "#F97316", color: "#fff", border: "none", borderRadius: 8, cursor: "pointer", fontWeight: 700 }}>Submit Application</button>
            <button onClick={() => setShowForm(false)} style={{ padding: "10px 16px", background: css.border, color: css.text, border: "none", borderRadius: 8, cursor: "pointer", fontWeight: 700 }}>Cancel</button>
          </div>
        </div>
      )}

      {/* Leave History */}
      <div style={cardStyle}>
        <h3 style={{ fontWeight: 700, fontSize: 14, marginBottom: 14, color: css.text }}>My Leave History</h3>
        {myLeaves.length === 0 ? (
          <p style={{ color: css.textMuted, textAlign: "center", padding: 30, fontSize: 13 }}>No leave applications yet. Apply for your first leave above.</p>
        ) : (
          myLeaves.reverse().map(l => (
            <div key={l.id} style={{ padding: "12px 0", borderBottom: `1px solid ${css.border}` }}>
              <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 4 }}>
                <div style={{ display: "flex", gap: 8, alignItems: "center" }}>
                  <span style={{ padding: "3px 8px", background: "#8B5CF620", color: "#8B5CF6", borderRadius: 20, fontSize: 12, fontWeight: 700 }}>{l.type}</span>
                  <span style={{ color: css.textMuted, fontSize: 12 }}>{l.days} day{l.days > 1 ? "s" : ""}</span>
                </div>
                <span style={{ padding: "4px 10px", borderRadius: 20, background: (leaveStatusColor[l.status] || "#888") + "20", color: leaveStatusColor[l.status] || "#888", fontSize: 12, fontWeight: 700, textTransform: "capitalize" }}>{l.status}</span>
              </div>
              <p style={{ fontSize: 12, color: css.textMuted }}>{l.from} → {l.to} · "{l.reason}"</p>
            </div>
          ))
        )}
      </div>
    </div>
  );
}

// ─── EMPLOYEE PAYSLIP ─────────────────────────────────────────────────────────
function EmpPayslip({ css, cardStyle, emp, attendance }) {
  const [selMonth, setSelMonth] = useState("2025-03");
  const empAtt = attendance.filter(a => a.empId === emp?.id && a.date.startsWith(selMonth));
  const presentDays = empAtt.filter(a => a.status === "present" || a.status === "late").length;
  const salary = emp?.salary || 50000;
  const perDay = salary / 22;
  const earned = Math.round(perDay * presentDays);
  const basic = Math.round(earned * 0.5);
  const hra = Math.round(earned * 0.2);
  const da = Math.round(earned * 0.1);
  const special = earned - basic - hra - da;
  const pf = Math.round(basic * 0.12);
  const esi = Math.round(earned * 0.0175);
  const tds = earned > 50000 ? Math.round(earned * 0.1) : 0;
  const net = earned - pf - esi - tds;

  return (
    <div>
      <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 20 }}>
        <h2 style={{ fontSize: 18, fontWeight: 800, color: css.text }}>My Payslip</h2>
        <input type="month" value={selMonth} onChange={e => setSelMonth(e.target.value)} style={{ background: css.input, border: `1px solid ${css.border}`, color: css.text, borderRadius: 8, padding: "7px 12px", fontSize: 13 }} />
      </div>

      <div style={{ ...cardStyle, background: "linear-gradient(135deg, #1E40AF 0%, #3B82F6 100%)", border: "none", marginBottom: 16 }}>
        <p style={{ color: "rgba(255,255,255,0.7)", fontSize: 12 }}>Net Pay for {selMonth}</p>
        <p style={{ color: "#fff", fontSize: 36, fontWeight: 900, letterSpacing: -1 }}>{fmt(net)}</p>
        <p style={{ color: "rgba(255,255,255,0.7)", fontSize: 13, marginTop: 4 }}>{presentDays} / 22 days worked</p>
      </div>

      <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12, marginBottom: 16 }}>
        <div style={cardStyle}>
          <p style={{ fontSize: 11, fontWeight: 700, color: "#10B981", textTransform: "uppercase", letterSpacing: 0.5, marginBottom: 10 }}>Earnings</p>
          {[["Basic", basic], ["HRA", hra], ["DA", da], ["Special", special]].map(([l, v]) => (
            <div key={l} style={{ display: "flex", justifyContent: "space-between", padding: "5px 0", borderBottom: `1px solid ${css.border}` }}>
              <span style={{ fontSize: 13, color: css.textMuted }}>{l}</span>
              <span style={{ fontSize: 13, color: css.text, fontWeight: 600 }}>{fmt(v)}</span>
            </div>
          ))}
          <div style={{ display: "flex", justifyContent: "space-between", padding: "8px 0 0" }}>
            <span style={{ fontSize: 13, fontWeight: 700, color: css.text }}>Gross</span>
            <span style={{ fontSize: 13, fontWeight: 700, color: "#10B981" }}>{fmt(earned)}</span>
          </div>
        </div>
        <div style={cardStyle}>
          <p style={{ fontSize: 11, fontWeight: 700, color: "#EF4444", textTransform: "uppercase", letterSpacing: 0.5, marginBottom: 10 }}>Deductions</p>
          {[["PF (12%)", pf], ["ESI (1.75%)", esi], ["TDS", tds]].map(([l, v]) => (
            <div key={l} style={{ display: "flex", justifyContent: "space-between", padding: "5px 0", borderBottom: `1px solid ${css.border}` }}>
              <span style={{ fontSize: 13, color: css.textMuted }}>{l}</span>
              <span style={{ fontSize: 13, color: "#EF4444", fontWeight: 600 }}>{fmt(v)}</span>
            </div>
          ))}
          <div style={{ display: "flex", justifyContent: "space-between", padding: "8px 0 0" }}>
            <span style={{ fontSize: 13, fontWeight: 700, color: css.text }}>Total</span>
            <span style={{ fontSize: 13, fontWeight: 700, color: "#EF4444" }}>-{fmt(pf + esi + tds)}</span>
          </div>
        </div>
      </div>

      <div style={{ ...cardStyle, border: `2px solid #3B82F6` }}>
        <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center" }}>
          <div>
            <p style={{ fontSize: 13, color: css.textMuted, fontWeight: 600 }}>NET PAY</p>
            <p style={{ fontSize: 28, fontWeight: 900, color: "#3B82F6" }}>{fmt(net)}</p>
          </div>
          <button style={{ padding: "10px 20px", background: "#3B82F6", color: "#fff", border: "none", borderRadius: 10, cursor: "pointer", fontWeight: 700, fontSize: 13, display: "flex", alignItems: "center", gap: 8 }}>
            <Icon name="download" size={16} color="#fff" /> Download
          </button>
        </div>
      </div>
    </div>
  );
}

// ─── EMPLOYEE PROFILE ─────────────────────────────────────────────────────────
function EmpProfile({ css, cardStyle, inputStyle, emp, showToast }) {
  const [editing, setEditing] = useState(false);
  const [form, setForm] = useState({ phone: emp?.phone || "", address: "Mumbai, Maharashtra", emergency: "9900001111" });

  return (
    <div>
      <h2 style={{ fontSize: 18, fontWeight: 800, color: css.text, marginBottom: 20 }}>My Profile</h2>
      {/* Avatar */}
      <div style={{ ...cardStyle, textAlign: "center", marginBottom: 16, padding: 28 }}>
        <div style={{ width: 72, height: 72, borderRadius: "50%", background: "linear-gradient(135deg, #3B82F6, #8B5CF6)", margin: "0 auto 12px", display: "flex", alignItems: "center", justifyContent: "center" }}>
          <span style={{ color: "#fff", fontSize: 24, fontWeight: 900 }}>{emp?.avatar}</span>
        </div>
        <h3 style={{ fontSize: 18, fontWeight: 900, color: css.text }}>{emp?.name}</h3>
        <p style={{ color: css.textMuted, fontSize: 13 }}>{emp?.role} · {emp?.dept}</p>
        <p style={{ color: "#3B82F6", fontSize: 12, fontWeight: 700, marginTop: 4 }}>{emp?.empId}</p>
      </div>

      {/* Details */}
      <div style={cardStyle}>
        <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 16 }}>
          <h3 style={{ fontWeight: 700, fontSize: 14, color: css.text }}>Personal Information</h3>
          <button onClick={() => setEditing(v => !v)} style={{ padding: "5px 12px", background: "#3B82F620", color: "#3B82F6", border: "none", borderRadius: 6, cursor: "pointer", fontSize: 12, fontWeight: 700 }}>
            {editing ? "Cancel" : "Edit"}
          </button>
        </div>
        {[["Employee ID", emp?.empId, false], ["Full Name", emp?.name, false], ["Email", emp?.email, false], ["Department", emp?.dept, false], ["Role", emp?.role, false], ["Join Date", emp?.joinDate, false], ["Phone", "phone", true], ["Address", "address", true], ["Emergency Contact", "emergency", true]].map(([label, key, editable]) => (
          <div key={label} style={{ padding: "10px 0", borderBottom: `1px solid ${css.border}` }}>
            <p style={{ fontSize: 11, color: css.textMuted, fontWeight: 700, textTransform: "uppercase", letterSpacing: 0.5, marginBottom: 3 }}>{label}</p>
            {editable && editing ? (
              <input value={form[key]} onChange={e => setForm(p => ({ ...p, [key]: e.target.value }))} style={{ ...inputStyle, padding: "5px 10px", fontSize: 13 }} />
            ) : (
              <p style={{ fontSize: 14, color: css.text, fontWeight: 500 }}>{editable ? form[key] : key}</p>
            )}
          </div>
        ))}
        {editing && (
          <button onClick={() => { setEditing(false); showToast("Profile updated!"); }}
            style={{ marginTop: 16, width: "100%", padding: "10px", background: "#3B82F6", color: "#fff", border: "none", borderRadius: 8, cursor: "pointer", fontWeight: 700 }}>
            Save Changes
          </button>
        )}
      </div>
    </div>
  );
}
