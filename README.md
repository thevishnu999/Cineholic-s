# Cineholic-s

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cineholic's - Movie Ticket Counter</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
            color: #e2e8f0;
        }
        
        .container {
            width: 90%;
            max-width: 1000px;
            background: rgba(30, 41, 59, 0.8);
            border-radius: 16px;
            overflow: hidden;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
            backdrop-filter: blur(10px);
        }
        
        header {
            background: rgba(15, 23, 42, 0.95);
            padding: 25px;
            text-align: center;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        h1 {
            font-size: 2.8rem;
            font-weight: 700;
            color: #fff;
            letter-spacing: 1px;
            margin-bottom: 5px;
        }
        
        .tagline {
            font-style: italic;
            font-size: 1.1rem;
            color: #94a3b8;
            margin-top: 10px;
        }
        
        .content {
            display: flex;
            flex-wrap: wrap;
        }
        
        .movie-selection {
            flex: 1;
            min-width: 300px;
            padding: 25px;
            background: rgba(15, 23, 42, 0.6);
            border-right: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .booking-form {
            flex: 2;
            min-width: 400px;
            padding: 25px;
        }
        
        h2 {
            font-size: 1.8rem;
            margin-bottom: 20px;
            color: #fff;
            position: relative;
            padding-bottom: 10px;
        }
        
        h2:after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 50px;
            height: 3px;
            background: #60a5fa;
            border-radius: 3px;
        }
        
        .movie {
            display: flex;
            align-items: center;
            margin-bottom: 15px;
            padding: 15px;
            border-radius: 12px;
            background: rgba(15, 23, 42, 0.5);
            cursor: pointer;
            transition: all 0.3s ease;
            border: 1px solid transparent;
        }
        
        .movie:hover {
            transform: translateY(-2px);
            border-color: rgba(96, 165, 250, 0.3);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }
        
        .movie.selected {
            background: rgba(30, 64, 175, 0.3);
            border: 1px solid #60a5fa;
        }
        
        .movie-poster {
            width: 60px;
            height: 80px;
            background: #334155;
            margin-right: 15px;
            border-radius: 5px;
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #60a5fa;
            font-size: 24px;
        }
        
        .movie-info h3 {
            margin-bottom: 5px;
            color: #fff;
        }
        
        .movie-info p {
            color: #94a3b8;
            font-size: 0.9rem;
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            color: #e2e8f0;
        }
        
        select, input {
            width: 100%;
            padding: 14px;
            border: none;
            border-radius: 10px;
            background: rgba(15, 23, 42, 0.6);
            color: #e2e8f0;
            font-size: 16px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            transition: all 0.3s ease;
        }
        
        select:focus, input:focus {
            outline: none;
            border-color: #60a5fa;
            box-shadow: 0 0 0 2px rgba(96, 165, 250, 0.2);
        }
        
        .showtime-buttons {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
            margin-bottom: 15px;
        }
        
        .time-btn {
            padding: 12px 18px;
            border: none;
            border-radius: 10px;
            background: rgba(15, 23, 42, 0.6);
            color: #e2e8f0;
            cursor: pointer;
            transition: all 0.3s ease;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .time-btn:hover {
            background: rgba(30, 64, 175, 0.3);
        }
        
        .time-btn.selected {
            background: #1d4ed8;
            color: #fff;
            border-color: #3b82f6;
        }
        
        .seats-container {
            background: rgba(15, 23, 42, 0.3);
            padding: 20px;
            border-radius: 12px;
            margin: 25px 0;
        }
        
        .screen {
            height: 25px;
            background: linear-gradient(90deg, #334155, #64748b, #334155);
            margin: 20px 0;
            border-radius: 3px;
            text-align: center;
            font-size: 14px;
            color: #e2e8f0;
            line-height: 25px;
            letter-spacing: 2px;
            text-transform: uppercase;
        }
        
        .seats {
            display: grid;
            grid-template-columns: repeat(8, 1fr);
            gap: 10px;
            margin: 20px 0;
        }
        
        .seat {
            width: 35px;
            height: 35px;
            background: #334155;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 12px;
            color: transparent;
        }
        
        .seat:hover {
            background: #475569;
            color: #fff;
        }
        
        .seat.selected {
            background: #60a5fa;
            color: #fff;
        }
        
        .seat.occupied {
            background: #ef4444;
            cursor: not-allowed;
        }
        
        .seats-label {
            display: flex;
            justify-content: space-between;
            margin-top: 15px;
            font-size: 0.9rem;
            color: #94a3b8;
        }
        
        .booking-summary {
            background: rgba(15, 23, 42, 0.5);
            padding: 20px;
            border-radius: 12px;
            margin-top: 20px;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .summary-item {
            display: flex;
            justify-content: space-between;
            margin-bottom: 10px;
            padding-bottom: 10px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .summary-item:last-child {
            border-bottom: none;
            font-weight: bold;
            color: #fff;
            font-size: 1.1rem;
            margin-top: 10px;
        }
        
        .book-btn {
            width: 100%;
            padding: 18px;
            border: none;
            border-radius: 12px;
            background: #3b82f6;
            color: white;
            font-size: 1.2rem;
            font-weight: 600;
            cursor: pointer;
            margin-top: 25px;
            transition: all 0.3s ease;
            letter-spacing: 1px;
        }
        
        .book-btn:hover {
            background: #2563eb;
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(37, 99, 235, 0.3);
        }
        
        footer {
            text-align: center;
            padding: 20px;
            background: rgba(15, 23, 42, 0.95);
            color: #94a3b8;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        @media (max-width: 768px) {
            .content {
                flex-direction: column;
            }
            
            .movie-selection {
                border-right: none;
                border-bottom: 1px solid rgba(255, 255, 255, 0.1);
            }
            
            h1 {
                font-size: 2.2rem;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>Cineholic's</h1>
            <p class="tagline">Your minimal movie experience</p>
        </header>
        
        <div class="content">
            <div class="movie-selection">
                <h2>Now Showing</h2>
                
                <div class="movie selected">
                    <div class="movie-poster">
                        <i class="fas fa-film"></i>
                    </div>
                    <div class="movie-info">
                        <h3>Quantum Dreams</h3>
                        <p>Sci-Fi | 2h 15m | PG-13</p>
                    </div>
                </div>
                
                <div class="movie">
                    <div class="movie-poster">
                        <i class="fas fa-film"></i>
                    </div>
                    <div class="movie-info">
                        <h3>Silent Echo</h3>
                        <p>Drama | 1h 50m | R</p>
                    </div>
                </div>
                
                <div class="movie">
                    <div class="movie-poster">
                        <i class="fas fa-film"></i>
                    </div>
                    <div class="movie-info">
                        <h3>Northern Lights</h3>
                        <p>Adventure | 2h 5m | PG</p>
                    </div>
                </div>
                
                <div class="movie">
                    <div class="movie-poster">
                        <i class="fas fa-film"></i>
                    </div>
                    <div class="movie-info">
                        <h3>Urban Legend</h3>
                        <p>Thriller | 2h 25m | R</p>
                    </div>
                </div>
            </div>
            
            <div class="booking-form">
                <h2>Book Your Tickets</h2>
                
                <div class="form-group">
                    <label for="date">Date</label>
                    <input type="date" id="date">
                </div>
                
                <div class="form-group">
                    <label>Show Time</label>
                    <div class="showtime-buttons">
                        <button class="time-btn">10:00 AM</button>
                        <button class="time-btn selected">1:30 PM</button>
                        <button class="time-btn">4:45 PM</button>
                        <button class="time-btn">8:00 PM</button>
                    </div>
                </div>
                
                <div class="form-group">
                    <label for="tickets">Number of Tickets</label>
                    <select id="tickets">
                        <option>1</option>
                        <option>2</option>
                        <option>3</option>
                        <option>4</option>
                        <option>5</option>
                        <option>6</option>
                    </select>
                </div>
                
                <div class="seats-container">
                    <h3>Select Seats</h3>
                    <div class="screen">Screen</div>
                    
                    <div class="seats">
                        <!-- Row A -->
                        <div class="seat">A1</div>
                        <div class="seat">A2</div>
                        <div class="seat">A3</div>
                        <div class="seat">A4</div>
                        <div class="seat">A5</div>
                        <div class="seat">A6</div>
                        <div class="seat">A7</div>
                        <div class="seat">A8</div>
                        
                        <!-- Row B -->
                        <div class="seat">B1</div>
                        <div class="seat">B2</div>
                        <div class="seat">B3</div>
                        <div class="seat occupied">B4</div>
                        <div class="seat occupied">B5</div>
                        <div class="seat">B6</div>
                        <div class="seat">B7</div>
                        <div class="seat">B8</div>
                        
                        <!-- Row C -->
                        <div class="seat">C1</div>
                        <div class="seat">C2</div>
                        <div class="seat occupied">C3</div>
                        <div class="seat occupied">C4</div>
                        <div class="seat occupied">C5</div>
                        <div class="seat occupied">C6</div>
                        <div class="seat">C7</div>
                        <div class="seat">C8</div>
                        
                        <!-- Row D -->
                        <div class="seat">D1</div>
                        <div class="seat selected">D2</div>
                        <div class="seat selected">D3</div>
                        <div class="seat occupied">D4</div>
                        <div class="seat occupied">D5</div>
                        <div class="seat occupied">D6</div>
                        <div class="seat">D7</div>
                        <div class="seat">D8</div>
                        
                        <!-- Row E -->
                        <div class="seat">E1</div>
                        <div class="seat">E2</div>
                        <div class="seat">E3</div>
                        <div class="seat">E4</div>
                        <div class="seat">E5</div>
                        <div class="seat">E6</div>
                        <div class="seat">E7</div>
                        <div class="seat">E8</div>
                    </div>
                    
                    <div class="seats-label">
                        <span><div class="seat" style="display: inline-block; margin-right: 5px;"></div> Available</span>
                        <span><div class="seat selected" style="display: inline-block; margin-right: 5px;"></div> Selected</span>
                        <span><div class="seat occupied" style="display: inline-block; margin-right: 5px;"></div> Occupied</span>
                    </div>
                </div>
                
                <div class="booking-summary">
                    <h3>Booking Summary</h3>
                    <div class="summary-item">
                        <span>Movie:</span>
                        <span>Quantum Dreams</span>
                    </div>
                    <div class="summary-item">
                        <span>Date:</span>
                        <span id="selected-date">Today</span>
                    </div>
                    <div class="summary-item">
                        <span>Time:</span>
                        <span>1:30 PM</span>
                    </div>
                    <div class="summary-item">
                        <span>Seats:</span>
                        <span>D2, D3</span>
                    </div>
                    <div class="summary-item">
                        <span>Tickets:</span>
                        <span>2</span>
                    </div>
                    <div class="summary-item">
                        <span>Total:</span>
                        <span>$24.00</span>
                    </div>
                </div>
                
                <button class="book-btn">Confirm Booking</button>
            </div>
        </div>
        
        <footer>
            <p>&copy; 2023 Cineholic's | Minimal Movie Experience</p>
        </footer>
    </div>

    <script>
        // Simple interactivity for demonstration
        document.addEventListener('DOMContentLoaded', function() {
            // Set today's date as default
            const today = new Date().toISOString().substr(0, 10);
            document.getElementById('date').value = today;
            document.getElementById('selected-date').textContent = today;
            
            // Movie selection
            const movies = document.querySelectorAll('.movie');
            movies.forEach(movie => {
                movie.addEventListener('click', () => {
                    movies.forEach(m => m.classList.remove('selected'));
                    movie.classList.add('selected');
                    updateBookingSummary();
                });
            });
            
            // Time selection
            const timeButtons = document.querySelectorAll('.time-btn');
            timeButtons.forEach(button => {
                button.addEventListener('click', () => {
                    timeButtons.forEach(b => b.classList.remove('selected'));
                    button.classList.add('selected');
                    updateBookingSummary();
                });
            });
            
            // Seat selection
            const seats = document.querySelectorAll('.seat:not(.occupied)');
            seats.forEach(seat => {
                seat.addEventListener('click', () => {
                    seat.classList.toggle('selected');
                    updateSeatSummary();
                });
            });
            
            // Update ticket count
            document.getElementById('tickets').addEventListener('change', function() {
                updateSeatSummary();
            });
            
            function updateSeatSummary() {
                const selectedSeats = document.querySelectorAll('.seat.selected');
                const ticketCount = parseInt(document.getElementById('tickets').value);
                
                // Simple validation - can't select more seats than tickets
                if (selectedSeats.length > ticketCount) {
                    alert(`You have only selected ${ticketCount} tickets. Please select fewer seats.`);
                    // Deselect extra seats
                    for (let i = ticketCount; i < selectedSeats.length; i++) {
                        selectedSeats[i].classList.remove('selected');
                    }
                }
                
                updateBookingSummary();
            }
            
            function updateBookingSummary() {
                const selectedSeats = document.querySelectorAll('.seat.selected');
                const seatNumbers = [];
                
                selectedSeats.forEach(seat => {
                    seatNumbers.push(seat.textContent);
                });
                
                document.querySelector('.booking-summary .summary-item:nth-child(4) span:last-child').textContent = 
                    seatNumbers.length ? seatNumbers.join(', ') : 'None';
                
                const ticketCount = parseInt(document.getElementById('tickets').value);
                document.querySelector('.booking-summary .summary-item:nth-child(5) span:last-child').textContent = 
                    ticketCount;
                
                document.querySelector('.booking-summary .summary-item:last-child span:last-child').textContent = 
                    '$' + (ticketCount * 12).toFixed(2);
                
                // Update movie title
                const selectedMovie = document.querySelector('.movie.selected h3').textContent;
                document.querySelector('.booking-summary .summary-item:nth-child(1) span:last-child').textContent = 
                    selectedMovie;
                
                // Update time
                const selectedTime = document.querySelector('.time-btn.selected').textContent;
                document.querySelector('.booking-summary .summary-item:nth-child(3) span:last-child').textContent = 
                    selectedTime;
            }
            
            // Book now button
            document.querySelector('.book-btn').addEventListener('click', function() {
                const selectedSeats = document.querySelectorAll('.seat.selected');
                if (selectedSeats.length === 0) {
                    alert('Please select at least one seat.');
                    return;
                }
                
                this.textContent = 'Booking...';
                this.disabled = true;
                
                // Simulate booking process
                setTimeout(() => {
                    alert('Booking confirmed! Enjoy your movie at Cineholic\'s!');
                    this.textContent = 'Confirm Booking';
                    this.disabled = false;
                }, 1500);
            });
        });
    </script>
</body>
</html>
