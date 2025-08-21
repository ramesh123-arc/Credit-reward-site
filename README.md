# Credit-reward-site
This project is a web-based credit rewards system where users can earn money credits by logging in and performing actions. Users receive a ₹10 signup bonus, a daily ₹10 login bonus, and can manually add ₹5 to their balance. There’s a built-in withdrawal feature allowing users to request withdrawals of their credits. You will get decent amount 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Credit Rewards System</title>
  <link rel="stylesheet" href="style.css"/>
</head>
<body>
  <div id="main-container"></div>
  <script src="app.js"></script>
</body>
</html>

body {
  font-family: Arial, sans-serif;
  background: #e6faf3;
  margin: 0;
}
#main-container {
  max-width: 400px;
  margin: 48px auto;
  padding: 24px 18px;
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 0 8px #96969688;
}
h2 {
  color: #26927a;
}
input, select {
  padding: 8px;
  margin: 8px 0;
  width: 100%;
}
button {
  background: #26927a;
  color: #fff;
  border: none;
  padding: 8px 16px;
  margin-top: 8px;
  border-radius: 6px;
  cursor: pointer;
}
button[disabled] {
  background: #d4d4d4;
  color: #888;
}
label {
  font-weight: bold;
}
hr {
  margin: 16px 0;
}
.admin-panel {
  background: #f7f7f7;
  border: 1px solid #eee;
  padding: 14px;
  border-radius: 6px;
  margin-bottom: 14px;
}
.withdrawal-status {
  padding: 2px 6px; border-radius: 3px; font-size: 0.95em;
}
.withdrawal-status.pending { background: #fff3cd; color: #8a6d3b; }
.withdrawal-status.approved { background: #d4edda; color: #155724; }
.withdrawal-status.rejected { background: #f8d7da; color: #721c24; }

// Simple client-side demo user management and admin/withdrawal logic (in-memory)
let users = [
  {
    username: "demo",
    password: "demo123",
    credits: 25,
    isAdmin: false,
    transactions: [
      { type: "signup_bonus", amount: 10, date: "2025-08-20", description: "Signup bonus" },
      { type: "manual_credit", amount: 5, date: "2025-08-20", description: "Manual credit" },
      { type: "daily_bonus", amount: 10, date: "2025-08-20", description: "Daily login bonus" },
    ],
    withdrawals: [],
    lastDailyBonus: null,
    joinDate: "2025-08-20"
  },
  // Example admin user
  {
    username: "admin",
    password: "admin123",
    credits: 0,
    isAdmin: true,
    transactions: [],
    withdrawals: [],
    lastDailyBonus: null,
    joinDate: "2025-08-21"
  }
];

let bonusRules = { signupBonus: 10, dailyBonus: 10, manualCredit: 5 };
let currentUser = null;

function showLogin() {
  document.getElementById("main-container").innerHTML = `
    <h2>Login</h2>
    <form id="loginForm">
      <label>Username:</label><br><input id="loginUsername"/><br>
      <label>Password:</label><br><input id="loginPassword" type="password"/><br>
      <button type="submit">Login</button>
    </form>
    <div>New user? <a href="#" id="showRegister">Register here</a></div>
  `;
  document.getElementById("loginForm").onsubmit = function(e){
    e.preventDefault();
    let username = document.getElementById("loginUsername").value.trim();
    let password = document.getElementById("loginPassword").value;
    let user = users.find(u => u.username === username && u.password === password);
    if (!user) {
      alert("Invalid credentials!");
      return;
    }
    currentUser = user;
    showDashboard();
  };
  document.getElementById("showRegister").onclick = showRegister;
}

function showRegister() {
  document.getElementById("main-container").innerHTML = `
    <h2>Register</h2>
    <form id="registerForm">
      <label>Username:</label><br><input id="regUsername"/><br>
      <label>Password:</label><br><input id="regPassword" type="password"/><br>
      <button type="submit">Register</button>
    </form>
    <div>Already have an account? <a href="#" id="showLogin">Login here</a></div>
  `;
  document.getElementById("registerForm").onsubmit = function(e){
    e.preventDefault();
    let username = document.getElementById("regUsername").value.trim();
    if (!username) return alert("Username required!");
    if (users.some(u => u.username === username)) {
      alert("Username taken!");
      return;
    }
    let password = document.getElementById("regPassword").value;
    let newUser = {
      username, password,
      credits: bonusRules.signupBonus,
      isAdmin: false,
      transactions: [
        { type: "signup_bonus", amount: bonusRules.signupBonus, date: today(), description: "Signup bonus" }
      ],
      withdrawals: [],
      lastDailyBonus: null,
      joinDate: today()
    };
    users.push(newUser);
    currentUser = newUser;
    alert("Registered and credited ₹10 signup bonus!");
    showDashboard();
  };
  document.getElementById("showLogin").onclick = showLogin;
}

function today() {
  return new Date().toISOString().slice(0,10);
}

function showDashboard() {
  // Daily bonus logic
  let canClaimDaily = !currentUser.lastDailyBonus || currentUser.lastDailyBonus !== today();
  let dash = `
    <h2>Welcome, ${currentUser.username}${currentUser.isAdmin ? ' <span style="color:#d77;font-size:1em;">(Admin)</span>' : ''}</h2>
    <div>
      <strong>Credits:</strong> ₹${currentUser.credits}
    </div>
    <button ${canClaimDaily ? "" : "disabled"} id="dailyBonusBtn">
      Claim Daily Bonus ₹${bonusRules.dailyBonus}
    </button>
    <button id="manualCreditBtn">Add ₹${bonusRules.manualCredit} credit</button>
    <button id="profileBtn">Go to Profile</button>
    ${currentUser.isAdmin ? '<button id="adminTabBtn">Admin Panel</button>' : ''}
    <button id="logoutBtn">Logout</button>
    <hr>
    <h3>Withdraw Credits</h3>
    <form id="withdrawalForm">
      <label>Amount to withdraw (₹):</label>
      <input type="number" id="withdrawAmount" min="1" max="${currentUser.credits}" />
      <button type="submit">Request Withdrawal</button>
    </form>
    <div>
      <h4>Withdrawal History:</h4>
      ${currentUser.withdrawals.length==0 ? "No withdrawals yet." : (`
      <ul>
        ${currentUser.withdrawals.map(w=>
          `<li>₹${w.amount} &nbsp;|&nbsp; <span class="withdrawal-status ${w.status}">${w.status}</span> &nbsp;|&nbsp; ${w.date}${w.reason?`: ${w.reason}`:''}</li>`).join("")
        }
      </ul>`)}
    </div>
  `;
  document.getElementById("main-container").innerHTML = dash;
  document.getElementById("profileBtn").onclick = showProfile;
  if(document.getElementById("adminTabBtn")) document.getElementById("adminTabBtn").onclick = showAdminPanel;
  document.getElementById("logoutBtn").onclick = function(){ currentUser = null; showLogin(); };

  document.getElementById("manualCreditBtn").onclick = function(){
    currentUser.credits += bonusRules.manualCredit;
    currentUser.transactions.push({ type: "manual_credit", amount: bonusRules.manualCredit, date: today(), description: "Manual credit" });
    alert(`₹${bonusRules.manualCredit} credited!`);
    showDashboard();
  };
  document.getElementById("dailyBonusBtn").onclick = function(){
    if (!canClaimDaily) {
      alert("Already claimed daily bonus today!");
      return;
    }
    currentUser.credits += bonusRules.dailyBonus;
    currentUser.transactions.push({ type: "daily_bonus", amount: bonusRules.dailyBonus, date: today(), description: "Daily login bonus" });
    currentUser.lastDailyBonus = today();
    alert(`₹${bonusRules.dailyBonus} daily bonus credited!`);
    showDashboard();
  };
  document.getElementById("withdrawalForm").onsubmit = function(e){
    e.preventDefault();
    let amt = +document.getElementById("withdrawAmount").value;
    if (isNaN(amt) || amt<1 || amt>currentUser.credits) return alert("Invalid amount!");
    currentUser.credits -= amt;
    currentUser.withdrawals.push({ amount: amt, date: today(), status: "pending" });
    currentUser.transactions.push({ type: "withdrawal", amount: -amt, date: today(), description: "Withdrawal requested" });
    alert(`Withdrawal request of ₹${amt} sent. Admin will review.`);
    showDashboard();
  };
}

function showProfile() {
  let profile = `
    <h2>${currentUser.username} Profile</h2>
    <div>Credits: ₹${currentUser.credits}</div>
    <div>Joined: ${currentUser.joinDate}</div>
    <div>Total Transactions: ${currentUser.transactions.length}</div>
    <div>
      <h4>Transaction History</h4>
      <ul>
      ${currentUser.transactions.map(t =>
        `<li>${t.date}: ${t.description} (${t.type}) ₹${t.amount}</li>`
      ).join("")}
      </ul>
    </div>
    <button id="dashboardBtn">Back to Dashboard</button>
  `;
  document.getElementById("main-container").innerHTML = profile;
  document.getElementById("dashboardBtn").onclick = showDashboard;
}

// --- Admin Panel ---
function showAdminPanel() {
  let adminUsers = users.filter(u=>!u.isAdmin);
  let pendingWithdrawals = [];
  adminUsers.forEach(user => {
    user.withdrawals.forEach((w, idx) => {
      if(w.status == "pending")
        pendingWithdrawals.push({user: user, idx: idx, ...w});
    });
  });
  let usersHTML = adminUsers.map(u => `
    <div style="border:1px solid #eee;padding:7px;margin-bottom:8px;">
      <strong>${u.username}</strong> | Credits: ₹${u.credits}
      <button onclick="editUserCredits('${u.username}')">Edit credits</button>
      <button onclick="deleteUser('${u.username}')">Delete user</button>
      <div>Withdrawals: ${u.withdrawals.length}</div>
    </div>
  `).join("");
  let withdrawalsHTML = pendingWithdrawals.length==0 ? "No pending withdrawals." : pendingWithdrawals.map((w,i)=>`
    <div class="admin-panel">
      <strong>User: ${w.user.username}</strong><br>
      <strong>Amount:</strong> ₹${w.amount}<br>
      <strong>Date:</strong> ${w.date}<br>
      <label>Action:</label>
      <button onclick="approveWithdrawal(${users.indexOf(w.user)},${w.idx})">Approve</button>
      <button onclick="rejectWithdrawal(${users.indexOf(w.user)},${w.idx})">Reject</button>
    </div>
  `).join("");
  let bonusEditHTML = `
    <div style="margin-top:18px;">
      <h3>Edit Bonus/Manual Credit Rules</h3>
      <form id="bonusForm">
        <label>Signup Bonus:</label><input type="number" id="signupBonusInp" value="${bonusRules.signupBonus}" /><br>
        <label>Daily Bonus:</label><input type="number" id="dailyBonusInp" value="${bonusRules.dailyBonus}" /><br>
        <label>Manual Credit:</label><input type="number" id="manualCreditInp" value="${bonusRules.manualCredit}" /><br>
        <button type="submit">Update</button>
      </form>
    </div>
  `;
  document.getElementById("main-container").innerHTML = `
    <h2>Admin Panel</h2>
    <div><strong>Users:</strong></div>${usersHTML}
    <hr>
    <div><strong>Pending Withdrawals Review:</strong></div>
    ${withdrawalsHTML}
    ${bonusEditHTML}
    <button id="adminDashboardBtn">Back to Dashboard</button>
  `;
  document.getElementById("adminDashboardBtn").onclick = showDashboard;
  document.getElementById("bonusForm").onsubmit = function(e){
    e.preventDefault();
    bonusRules.signupBonus = +document.getElementById("signupBonusInp").value;
    bonusRules.dailyBonus = +document.getElementById("dailyBonusInp").value;
    bonusRules.manualCredit = +document.getElementById("manualCreditInp").value;
    alert("Bonus/credit rules updated!");
    showAdminPanel();
  };
}

// Helper admin functions
window.editUserCredits = function(username){
  let user = users.find(u=>u.username===username);
  let newCredits = prompt("Enter new credits for " + username, user.credits);
  if(newCredits!==null && !isNaN(+newCredits)){
    user.credits = +newCredits;
    alert("Credits updated.");
    showAdminPanel();
  }
};

window.deleteUser = function(username){
  if(confirm(`Delete user ${username}?`)){
    users = users.filter(u=>u.username!==username);
    alert("User deleted.");
    showAdminPanel();
  }
};

window.approveWithdrawal = function(uIdx, wIdx){
  let user = users[uIdx];
  user.withdrawals[wIdx].status = "approved";
  user.withdrawals[wIdx].reason = "Admin approved";
  alert("Withdrawal approved.");
  showAdminPanel();
};

window.rejectWithdrawal = function(uIdx, wIdx){
  let user = users[uIdx];
  user.withdrawals[wIdx].status = "rejected";
  user.withdrawals[wIdx].reason = "Admin rejected";
  // Refund credits
  user.credits += user.withdrawals[wIdx].amount;
  alert("Withdrawal rejected, amount refunded.");
  showAdminPanel();
};

// ===== INIT =====
window.onload = showLogin;
