# MediToken Clinic Management System

A comprehensive clinic token management system with doctor dashboards, QR code integration, and notification features.

## Features

### 🏥 Clinic Features
- **Token Generation**: Automated token system for patient queue management
- **Doctor Selection**: Choose from multiple specialists
- **Real-time Dashboard**: Monitor patient flow and token status
- **QR Code Tokens**: Generate scannable QR codes for each patient
- **Print Tokens**: Physical token printing capability

### 👨‍⚕️ Doctor Dashboard
- **Call Next Patient**: Manage patient queue efficiently
- **Mark as Completed**: Track consultation status
- **View Patient History**: Access recent consultation records
- **QR Code Scanner**: Scan patient QR codes for quick check-in
- **Patient Notifications**: Send SMS/WhatsApp notifications
- **Real-time Updates**: Live patient queue and status updates

### 📱 Notification System
- **Twilio SMS Integration**: Send SMS notifications to patients
- **WhatsApp Business API**: WhatsApp messaging for patient communication
- **Automated Messages**:
  - "Your token is next"
  - "Doctor is available"
  - Custom messages

### 🔄 QR Code System
- **Patient QR Generation**: Unique QR codes for each token
- **Clinic Scanning**: QR code readers at clinic entrances
- **Quick Check-in**: Instant patient identification

## File Structure

```
clinical.html/
├── index.html              # Main clinic website
├── patient-details.html    # Patient registration & token generation
├── doctor-dashboard.html   # Doctor management interface
├── notification-api.js     # API integration for notifications
└── contact.html           # Contact information
```

## Setup Instructions

### 1. Local Development
```bash
cd clinical.html
python -m http.server 8000
```
Open `http://localhost:8000` in your browser.

### 2. API Configuration

#### Twilio SMS Setup
1. Create a Twilio account at https://www.twilio.com
2. Get your Account SID, Auth Token, and Phone Number
3. Update `notification-api.js`:
```javascript
const response = await fetch(`${API_BASE_URL}/twilio/send-sms`, {
    headers: {
        'Authorization': 'Bearer YOUR_TWILIO_API_KEY'
    },
    // ... rest of config
});
```

#### WhatsApp Business API Setup
1. Apply for WhatsApp Business API at https://developers.facebook.com/products/whatsapp/
2. Get your API credentials
3. Update the WhatsApp API calls in `notification-api.js`

### 3. QR Code Scanning
The system uses ZXing library for QR code scanning. Camera permissions are required for the scanner to work.

## Usage

### For Patients
1. Visit the main website
2. Fill out patient details
3. Select preferred doctor
4. Generate token with QR code
5. Print or save the token
6. Scan QR code at clinic entrance

### For Doctors
1. Access doctor dashboard from the main website
2. View waiting patients queue
3. Call next patient
4. Mark consultations as completed
5. Send notifications to patients
6. Scan patient QR codes for check-in

### For Clinic Staff
1. Monitor the main dashboard
2. Manage token distribution
3. Oversee doctor assignments
4. Handle patient flow

## Technical Details

### Technologies Used
- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Styling**: Custom CSS with Poppins font
- **Icons**: Font Awesome 6.4.0
- **QR Codes**: QRCode.js library
- **QR Scanning**: ZXing library
- **Storage**: LocalStorage for data persistence
- **APIs**: Twilio SMS, WhatsApp Business API

### Browser Compatibility
- Chrome 80+
- Firefox 75+
- Safari 13+
- Edge 80+

### Mobile Responsiveness
Fully responsive design that works on all device sizes.

## Security Notes

- Patient data is stored locally (LocalStorage)
- For production, implement proper backend storage
- API keys should be stored securely (environment variables)
- Implement user authentication for doctor dashboards

## Future Enhancements

- [ ] User authentication system
- [ ] Database integration (MongoDB/PostgreSQL)
- [ ] Real-time notifications with WebSockets
- [ ] Appointment scheduling
- [ ] Patient medical records
- [ ] Multi-language support
- [ ] Analytics dashboard

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support or questions, please contact:
- Email: info@meditoken.com
- Phone: +91 98435 93154</content>
<parameter name="filePath">c:\Users\Dell\Desktop\clinical.html\README.md