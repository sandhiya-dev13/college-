<!DOCTYPE html>  <html lang="en">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />  
  <title>Bus Ticket Booking</title>  
  <style>  
    :root {  
      --bg: #f4f7fb;  
      --surface: #ffffff;  
      --text: #142033;  
      --muted: #64748b;  
      --primary: #1d4ed8;  
      --primary-hover: #1e40af;  
      --success: #059669;  
      --danger: #dc2626;  
      --border: #e2e8f0;  
      --shadow: 0 8px 24px rgba(15, 23, 42, 0.06);  
      --radius: 14px;  
    }  * {  
  box-sizing: border-box;  
  margin: 0;  
  padding: 0;  
}  

body {  
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;  
  background: var(--bg);  
  color: var(--text);  
  line-height: 1.5;  
}  

.container {  
  max-width: 1180px;  
  margin: 0 auto;  
  padding: 0 16px;  
}  

.hidden {  
  display: none !important;  
}  

.muted {  
  color: var(--muted);  
  font-size: 0.9rem;  
}  

/* Header */  
.topbar {  
  background: linear-gradient(135deg, #0f172a, #1d4ed8);  
  color: #fff;  
  padding: 16px 0;  
  box-shadow: 0 4px 16px rgba(29, 78, 216, 0.25);  
}  

.topbar-inner {  
  display: flex;  
  align-items: center;  
  justify-content: space-between;  
  gap: 12px;  
}  

.brand {  
  display: flex;  
  align-items: center;  
  gap: 12px;  
}  

.brand-badge {  
  font-size: 1.8rem;  
  background: rgba(255, 255, 255, 0.15);  
  width: 48px;  
  height: 48px;  
  border-radius: 12px;  
  display: grid;  
  place-items: center;  
}  

.brand h1 {  
  font-size: 1.3rem;  
  font-weight: 700;  
}  

.brand p {  
  font-size: 0.8rem;  
  opacity: 0.85;  
}  

.pill {  
  background: rgba(255, 255, 255, 0.16);  
  padding: 6px 12px;  
  border-radius: 999px;  
  font-size: 0.85rem;  
  font-weight: 600;  
}  

/* Layout */  
.main-grid {  
  display: grid;  
  grid-template-columns: 1.55fr 1fr;  
  gap: 20px;  
  padding-top: 22px;  
  padding-bottom: 40px;  
}  

.left-col,  
.right-col {  
  display: flex;  
  flex-direction: column;  
  gap: 18px;  
}  

.card {  
  background: var(--surface);  
  border: 1px solid var(--border);  
  border-radius: var(--radius);  
  padding: 18px;  
  box-shadow: var(--shadow);  
}  

.card h2 {  
  font-size: 1.1rem;  
  margin-bottom: 12px;  
}  

.section-head {  
  display: flex;  
  align-items: center;  
  justify-content: space-between;  
  gap: 10px;  
  margin-bottom: 12px;  
}  

.section-head h2 {  
  margin-bottom: 0;  
}  

/* Form & Inputs */  
.search-grid {  
  display: grid;  
  grid-template-columns: repeat(2, 1fr);  
  gap: 12px;  
}  

.field {  
  display: flex;  
  flex-direction: column;  
  gap: 5px;  
}  

.field label {  
  font-size: 0.82rem;  
  font-weight: 600;  
  color: #334155;  
}  

.field input,  
.field select {  
  padding: 10px 12px;  
  border: 1px solid #cbd5e1;  
  border-radius: 10px;  
  font-size: 0.95rem;  
  background: #fff;  
  color: var(--text);  
}  

.field input:focus,  
.field select:focus {  
  outline: none;  
  border-color: var(--primary);  
  box-shadow: 0 0 0 3px rgba(29, 78, 216, 0.12);  
}  

.search-btn-wrap {  
  grid-column: 1 / -1;  
}  

/* Buttons */  
.btn {  
  border: none;  
  border-radius: 10px;  
  padding: 10px 16px;  
  font-size: 0.92rem;  
  font-weight: 600;  
  cursor: pointer;  
  transition: 0.18s ease;  
}  

.btn-primary {  
  background: var(--primary);  
  color: #fff;  
  width: 100%;  
}  

.btn-primary:hover {  
  background: var(--primary-hover);  
}  

.btn-success {  
  background: var(--success);  
  color: #fff;  
}  

.btn-success:hover {  
  filter: brightness(0.94);  
}  

.btn-ghost {  
  background: #f1f5f9;  
  color: var(--text);  
}  

.btn-danger-sm {  
  background: #fee2e2;  
  color: var(--danger);  
  padding: 6px 10px;  
  font-size: 0.78rem;  
}  

/* Bus Cards */  
.bus-list {  
  display: flex;  
  flex-direction: column;  
  gap: 12px;  
}  

.bus-item {  
  border: 1px solid var(--border);  
  border-radius: 12px;  
  padding: 14px;  
  display: flex;  
  flex-wrap: wrap;  
  justify-content: space-between;  
  align-items: center;  
  gap: 12px;  
  background: #fcfdff;  
}  

.bus-item:hover {  
  border-color: #93c5fd;  
}  

.bus-name {  
  font-weight: 700;  
  font-size: 1rem;  
}  

.bus-type-tag {  
  display: inline-block;  
  font-size: 0.75rem;  
  font-weight: 600;  
  background: #dbeafe;  
  color: var(--primary);  
  padding: 2px 8px;  
  border-radius: 999px;  
  margin-left: 6px;  
}  

.bus-right {  
  text-align: right;  
}  

.bus-price {  
  font-size: 1.1rem;  
  font-weight: 800;  
  color: var(--text);  
}  

/* Seat Grid */  
.legend {  
  display: flex;  
  gap: 16px;  
  flex-wrap: wrap;  
  margin-bottom: 14px;  
  font-size: 0.85rem;  
}  

.dot {  
  display: inline-block;  
  width: 13px;  
  height: 13px;  
  border-radius: 4px;  
  margin-right: 5px;  
  vertical-align: middle;  
}  

.dot.available {  
  background: #e2e8f0;  
  border: 1px solid #94a3b8;  
}  

.dot.selected {  
  background: var(--primary);  
}  

.dot.booked {  
  background: #fca5a5;  
}  

.bus-deck {  
  background: #f8fafc;  
  border: 1.5px dashed #cbd5e1;  
  border-radius: 12px;  
  padding: 14px;  
  margin-bottom: 16px;  
}  

.driver-tag {  
  text-align: right;  
  font-size: 0.78rem;  
  font-weight: 700;  
  color: #475569;  
  margin-bottom: 10px;  
}  

.seat-grid {  
  display: grid;  
  grid-template-columns: repeat(5, 1fr);  
  gap: 8px;  
}  

.seat {  
  padding: 9px 4px;  
  border-radius: 8px;  
  border: 1px solid #cbd5e1;  
  background: #fff;  
  font-size: 0.8rem;  
  font-weight: 700;  
  cursor: pointer;  
  text-align: center;  
}  

.seat:hover:not(:disabled) {  
  border-color: var(--primary);  
}  

.seat.selected {  
  background: var(--primary);  
  color: #fff;  
  border-color: var(--primary);  
}  

.seat.booked {  
  background: #fee2e2;  
  color: #991b1b;  
  border-color: #fca5a5;  
  cursor: not-allowed;  
}  

/* Passenger & Summary */  
.passenger-box h3 {  
  font-size: 1rem;  
  margin-bottom: 10px;  
}  

.passenger-grid {  
  display: grid;  
  grid-template-columns: repeat(3, 1fr);  
  gap: 10px;  
  margin-bottom: 14px;  
}  

.summary-bar {  
  display: flex;  
  justify-content: space-between;  
  align-items: center;  
  gap: 12px;  
  padding-top: 12px;  
  border-top: 1px solid var(--border);  
}  

.fare-line {  
  font-size: 1.05rem;  
}  

/* Ticket Receipt & Bookings */  
.ticket-card {  
  border: 2px solid var(--success);  
}  

.ticket-header {  
  display: flex;  
  justify-content: space-between;  
  align-items: center;  
  padding-bottom: 10px;  
  margin-bottom: 10px;  
  border-bottom: 1px dashed #cbd5e1;  
}  

.ticket-tag {  
  background: #d1fae5;  
  color: #065f46;  
  font-size: 0.75rem;  
  font-weight: 800;  
  padding: 4px 8px;  
  border-radius: 6px;  
}  

.ticket-id {  
  font-weight: 800;  
  color: var(--primary);  
}  

.ticket-row {  
  display: flex;  
  justify-content: space-between;  
  font-size: 0.88rem;  
  padding: 4px 0;  
}  

.bookings-list {  
  display: flex;  
  flex-direction: column;  
  gap: 10px;  
}  

.booking-item {  
  border: 1px solid var(--border);  
  border-radius: 10px;  
  padding: 10px 12px;  
  background: #f8fafc;  
}  

.booking-top {  
  display: flex;  
  justify-content: space-between;  
  align-items: center;  
  font-weight: 700;  
  font-size: 0.9rem;  
}  

.cancel-link {  
  background: none;  
  border: none;  
  color: var(--danger);  
  font-size: 0.78rem;  
  font-weight: 700;  
  cursor: pointer;  
}  

@media (max-width: 860px) {  
  .main-grid {  
    grid-template-columns: 1fr;  
  }  

  .passenger-grid {  
    grid-template-columns: 1fr;  
  }  
}

  </style>  
</head>  
<body>  
  <header class="topbar">  
    <div class="container topbar-inner">  
      <div class="brand">  
        <span class="brand-badge">🚌</span>  
        <div>  
          <h1>Bus Ticket Booking</h1>  
          <p>Fast & Easy Bus Ticket Booking</p>  
        </div>  
      </div>  
      <div class="header-stats">  
        <span id="bookedCountBadge" class="pill">Booked: 0</span>  
      </div>  
    </div>  
  </header>    <main class="container main-grid">  
    <!-- Left / Main Column: Search + Buses + Seat Picker -->  
    <section class="left-col">  
      <!-- Search Card -->  
      <div class="card search-card">  
        <h2>Find Your Bus</h2>  
        <form id="searchForm" class="search-grid">  
          <div class="field">  
            <label for="fromCity">From</label>  
            <select id="fromCity">  
              <option value="Chennai">Chennai</option>  
              <option value="Coimbatore">Coimbatore</option>  
              <option value="Madurai">Madurai</option>  
              <option value="Salem">Salem</option>  
              <option value="Trichy">Trichy</option>  
            </select>  
          </div>  <div class="field">  
        <label for="toCity">To</label>  
        <select id="toCity">  
          <option value="Madurai" selected>Madurai</option>  
          <option value="Chennai">Chennai</option>  
          <option value="Coimbatore">Coimbatore</option>  
          <option value="Salem">Salem</option>  
          <option value="Trichy">Trichy</option>  
        </select>  
      </div>  

      <div class="field">  
        <label for="travelDate">Journey Date</label>  
        <input type="date" id="travelDate" required />  
      </div>  

      <div class="field">  
        <label for="busTypeFilter">Bus Type</label>  
        <select id="busTypeFilter">  
          <option value="ALL">All Types</option>  
          <option value="AC Sleeper">AC Sleeper</option>  
          <option value="Deluxe AC">Deluxe AC</option>  
          <option value="Semi-Sleeper">Semi-Sleeper</option>  
        </select>  
      </div>  

      <div class="field search-btn-wrap">  
        <button type="submit" class="btn btn-primary">Search Buses</button>  
      </div>  
    </form>  
  </div>  

  <!-- Available Buses -->  
  <div class="card">  
    <div class="section-head">  
      <h2>Available Buses</h2>  
      <span id="routeSummary" class="muted"></span>  
    </div>  
    <div id="busList" class="bus-list"></div>  
  </div>  

  <!-- Seat Selection & Passenger Form -->  
  <div id="seatSection" class="card hidden">  
    <div class="section-head">  
      <div>  
        <h2 id="selectedBusTitle">Select Seats</h2>  
        <p id="selectedBusMeta" class="muted"></p>  
      </div>  
      <button id="closeSeatBtn" class="btn btn-ghost" type="button">Change Bus</button>  
    </div>  

    <div class="legend">  
      <span><i class="dot available"></i> Available</span>  
      <span><i class="dot selected"></i> Selected</span>  
      <span><i class="dot booked"></i> Booked</span>  
    </div>  

    <div class="bus-deck">  
      <div class="driver-tag">Driver</div>  
      <div id="seatGrid" class="seat-grid"></div>  
    </div>  

    <form id="bookingForm" class="passenger-box">  
      <h3>Passenger Details</h3>  
      <div class="passenger-grid">  
        <div class="field">  
          <label for="passengerName">Full Name</label>  
          <input type="text" id="passengerName" placeholder="e.g. Karthik Raja" required />  
        </div>  
        <div class="field">  
          <label for="passengerAge">Age</label>  
          <input type="number" id="passengerAge" min="1" max="110" placeholder="24" required />  
        </div>  
        <div class="field">  
          <label for="passengerPhone">Mobile Number</label>  
          <input type="tel" id="passengerPhone" pattern="[0-9]{10}" placeholder="10-digit number" required />  
        </div>  
      </div>  

      <div class="summary-bar">  
        <div>  
          <p class="muted">Selected Seats: <strong id="selectedSeatsText">None</strong></p>  
          <p class="fare-line">Total Fare: <strong id="totalFareText">₹0</strong></p>  
        </div>  
        <button type="submit" class="btn btn-success">Confirm Ticket</button>  
      </div>  
    </form>  
  </div>  
</section>  

<!-- Right Column: Latest Ticket + My Bookings -->  
<aside class="right-col">  
  <div id="ticketReceiptCard" class="card ticket-card hidden">  
    <div class="ticket-header">  
      <span class="ticket-tag">CONFIRMED E-TICKET</span>  
      <span id="ticketIdText" class="ticket-id">#BT1001</span>  
    </div>  
    <div id="ticketBody" class="ticket-body"></div>  
  </div>  

  <div class="card">  
    <div class="section-head">  
      <h2>My Bookings</h2>  
      <button id="clearAllBtn" class="btn btn-danger-sm" type="button">Clear All</button>  
    </div>  
    <div id="myBookingsList" class="bookings-list">  
      <p class="muted empty-msg">No tickets booked yet.</p>  
    </div>  
  </div>  
</aside>

  </main>    <script>  
    const BUSES = [  
      {  
        id: "B1",  
        name: "KPN Royal Express",  
        type: "AC Sleeper",  
        from: "Chennai",  
        to: "Madurai",  
        depart: "21:30",  
        arrive: "05:30",  
        price: 950,  
        totalSeats: 20,  
        preBooked: [2, 3, 8, 14]  
      },  
      {  
        id: "B2",  
        name: "Parveen Intercity",  
        type: "Deluxe AC",  
        from: "Chennai",  
        to: "Madurai",  
        depart: "22:45",  
        arrive: "06:45",  
        price: 720,  
        totalSeats: 20,  
        preBooked: [1, 6, 11]  
      },  
      {  
        id: "B3",  
        name: "Vaigai Superfast",  
        type: "Semi-Sleeper",  
        from: "Madurai",  
        to: "Chennai",  
        depart: "21:00",  
        arrive: "05:00",  
        price: 550,  
        totalSeats: 20,  
        preBooked: [4, 5, 19]  
      },  
      {  
        id: "B4",  
        name: "Kovai Night Rider",  
        type: "AC Sleeper",  
        from: "Coimbatore",  
        to: "Chennai",  
        depart: "22:00",  
        arrive: "06:15",  
        price: 890,  
        totalSeats: 20,  
        preBooked: [7, 12, 15]  
      },  
      {  
        id: "B5",  
        name: "Salem Express Line",  
        type: "Deluxe AC",  
        from: "Salem",  
        to: "Trichy",  
        depart: "07:30",  
        arrive: "10:15",  
        price: 340,  
        totalSeats: 20,  
        preBooked: [3, 9]  
      }  
    ];  
  
    const STORAGE_KEY = "bustracker_bookings_v1";  
  
    let bookings = loadBookings();  
    let activeBus = null;  
    let selectedSeats = [];  
  
    const searchForm = document.getElementById("searchForm");  
    const fromCity = document.getElementById("fromCity");  
    const toCity = document.getElementById("toCity");  
    const travelDate = document.getElementById("travelDate");  
    const busTypeFilter = document.getElementById("busTypeFilter");  
    const busList = document.getElementById("busList");  
    const routeSummary = document.getElementById("routeSummary");  
  
    const seatSection = document.getElementById("seatSection");  
    const selectedBusTitle = document.getElementById("selectedBusTitle");  
    const selectedBusMeta = document.getElementById("selectedBusMeta");  
    const closeSeatBtn = document.getElementById("closeSeatBtn");  
    const seatGrid = document.getElementById("seatGrid");  
  
    const bookingForm = document.getElementById("bookingForm");  
    const passengerName = document.getElementById("passengerName");  
    const passengerAge = document.getElementById("passengerAge");  
    const passengerPhone = document.getElementById("passengerPhone");  
    const selectedSeatsText = document.getElementById("selectedSeatsText");  
    const totalFareText = document.getElementById("totalFareText");  
  
    const ticketReceiptCard = document.getElementById("ticketReceiptCard");  
    const ticketIdText = document.getElementById("ticketIdText");  
    const ticketBody = document.getElementById("ticketBody");  
    const myBookingsList = document.getElementById("myBookingsList");  
    const bookedCountBadge = document.getElementById("bookedCountBadge");  
    const clearAllBtn = document.getElementById("clearAllBtn");  
  
    const todayISO = new Date().toISOString().split("T")[0];  
    travelDate.value = todayISO;  
    travelDate.min = todayISO;  
  
    function loadBookings() {  
      try {  
        return JSON.parse(localStorage.getItem(STORAGE_KEY)) || [];  
      } catch {  
        return [];  
      }  
    }  
  
    function saveBookings() {  
      localStorage.setItem(STORAGE_KEY, JSON.stringify(bookings));  
    }  
  
    function getBookedSeatsForBus(busId, date) {  
      const bus = BUSES.find((b) => b.id === busId);  
      const baseBooked = new Set(bus ? bus.preBooked : []);  
      bookings.forEach((bk) => {  
        if (bk.busId === busId && bk.date === date) {  
          bk.seats.forEach((s) => baseBooked.add(s));  
        }  
      });  
      return baseBooked;  
    }  
  
    function renderBuses() {  
      const from = fromCity.value;  
      const to = toCity.value;  
      const type = busTypeFilter.value;  
      const date = travelDate.value;  
  
      routeSummary.textContent = `${from} → ${to} (${date})`;  
  
      if (from === to) {  
        busList.innerHTML = `<p class="muted">From and To cities are the same. Please choose different cities.</p>`;  
        return;  
      }  
  
      const matches = BUSES.filter(  
        (b) => b.from === from && b.to === to && (type === "ALL" || b.type === type)  
      );  
  
      const listToShow = matches.length > 0 ? matches : BUSES;  
      if (matches.length === 0) {  
        routeSummary.textContent = `Showing sample routes (No direct bus for ${from} → ${to} in demo)`;  
      }  
  
      busList.innerHTML = listToShow  
        .map((bus) => {  
          const bookedSet = getBookedSeatsForBus(bus.id, date);  
          const seatsLeft = bus.totalSeats - bookedSet.size;  
          return `  
            <div class="bus-item">  
              <div>  
                <div class="bus-name">  
                  ${bus.name}  
                  <span class="bus-type-tag">${bus.type}</span>  
                </div>  
                <p class="muted">${bus.from} → ${bus.to} • ${bus.depart} - ${bus.arrive}</p>  
                <p class="muted">Seats available: <strong>${seatsLeft}</strong> / ${bus.totalSeats}</p>  
              </div>  
              <div class="bus-right">  
                <div class="bus-price">₹${bus.price}</div>  
                <button class="btn btn-primary" style="margin-top:6px;width:auto;" onclick="openSeatPicker('${bus.id}')">  
                  Select Seats  
                </button>  
              </div>  
            </div>  
          `;  
        })  
        .join("");  
    }  
  
    window.openSeatPicker = function (busId) {  
      const bus = BUSES.find((b) => b.id === busId);  
      if (!bus) return;  
  
      activeBus = bus;  
      selectedSeats = [];  
      seatSection.classList.remove("hidden");  
      selectedBusTitle.textContent = `${bus.name} — Select Seats`;  
      selectedBusMeta.textContent = `${bus.from} → ${bus.to} | ${travelDate.value} | ₹${bus.price} per seat`;  
  
      renderSeats();  
      updateFareSummary();  
      seatSection.scrollIntoView({ behavior: "smooth" });  
    };  
  
    function renderSeats() {  
      if (!activeBus) return;  
      const bookedSet = getBookedSeatsForBus(activeBus.id, travelDate.v   
Give ppt