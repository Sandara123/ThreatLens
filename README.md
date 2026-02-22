# ThreatLens 🔍

**Email Threat Analysis Platform**

A modern, responsive web-based tool for analyzing email threats, detecting phishing attempts, malware indicators, and social engineering tactics. Built for security analysts, SOC teams, and anyone concerned about email security.

![ThreatLens](https://img.shields.io/badge/version-1.0-blue) ![License](https://img.shields.io/badge/license-MIT-green) ![Responsive](https://img.shields.io/badge/responsive-yes-brightgreen)

---

## ✨ Features

### 🔍 **Email Threat Analysis**
- Real-time heuristic analysis of email content
- Detection of phishing, malware, spoofing, spam, and social engineering
- Risk scoring from 0-100 with letter grades (A-F)
- Category-based threat classification

### 🎯 **IOC Extraction**
- Automatic extraction of Indicators of Compromise:
  - URLs and suspicious links
  - IP addresses
  - Domain names
  - Email addresses
- One-click copy functionality for threat intelligence sharing

### ⚡ **Response Actions**
- Priority-based SOC response recommendations
- Contextual actions based on threat severity
- Immediate, High, and Standard priority levels
- Incident response workflow guidance

### 🛡️ **MITRE ATT&CK Mapping**
- Automatic mapping to MITRE ATT&CK techniques
- Tactic and technique identification
- Real-world threat alignment

### 📊 **Analysis History**
- Session-based analysis tracking
- Quick reload of previous analyses
- Detailed metadata for each scan

### 🧪 **Sample Emails**
- 6 pre-built sample emails for testing:
  - PayPal phishing
  - Invoice malware delivery
  - Microsoft 365 brand impersonation
  - Ransomware extortion
  - Lottery scam
  - Clean business email

### 📱 **Fully Responsive Design**
- Desktop, tablet, and mobile optimized
- Adaptive layouts for all screen sizes
- Touch-friendly interface

### ♿ **Accessibility Features**
- ARIA labels and roles for screen readers
- Semantic HTML structure
- Keyboard navigation support
- High contrast dark theme

---

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No server or installation required!

### Installation

1. **Clone or Download the Repository**
   ```bash
   git clone https://github.com/yourusername/threatlens.git
   cd threatlens
   ```

2. **Open in Browser**
   - Simply open `index.html` in your web browser
   - Or use a local server:
     ```bash
     # Python 3
     python -m http.server 8000
     
     # Node.js
     npx serve
     ```

3. **Start Analyzing**
   - No configuration needed - works out of the box!

---

## 📖 Usage

### Analyzing an Email

1. **Navigate to the ANALYZE tab**
2. **Fill in the email details:**
   - **From**: Sender's email address
   - **To**: Recipient's email address
   - **Subject**: Email subject line (required if body is empty)
   - **Body**: Full email content (paste the entire email text)
   - **Headers**: Raw email headers (optional but recommended for better analysis)

3. **Click "⚡ ANALYZE THREAT"**
4. **View Results** in the automatically opened RESULTS tab

### Understanding Results

#### **Risk Banner**
- **Letter Grade (A-F)**: Overall threat assessment
- **Risk Score (0-100)**: Numerical threat level
- **Threat Level**: Critical, High, Medium, Low, or Clean

#### **Category Breakdown**
- Phishing indicators detected
- Malicious links found
- Spoofing attempts
- Malware indicators
- Spam signals

#### **Findings List**
Each finding includes:
- **Severity**: Critical, High, Medium, Low
- **Description**: What was detected
- **Matched Content**: Actual text that triggered the alert

### Extracting IOCs

1. After analysis, navigate to **IOC EXTRACTOR** tab
2. View all extracted indicators organized by type
3. Click **COPY** button to copy any IOC to clipboard
4. Use for threat intelligence platforms, SIEM, or blocklists

### Response Actions

1. Navigate to **RESPONSE ACTIONS** tab
2. Review prioritized recommendations
3. Follow SOC best practices for incident response
4. Document actions in your ticketing system

### MITRE ATT&CK Mapping

1. Navigate to **MITRE ATT&CK** tab
2. View mapped techniques and tactics
3. Reference technique IDs in your threat intelligence
4. Align with organizational security frameworks

---

## 🎨 Project Structure

```
ThreatLens/
│
├── index.html          # Main HTML file with application structure
├── style.css           # Separated stylesheet with responsive design
└── README.md           # This file
```

### Key Technologies
- **HTML5**: Semantic structure with accessibility features
- **CSS3**: Modern styling with CSS Grid, Flexbox, animations
- **Vanilla JavaScript**: No dependencies, pure JS for analysis engine
- **Google Fonts**: Share Tech Mono and Exo 2

---

## 🔧 Technical Details

### Detection Engine

The analysis engine uses **heuristic pattern matching** with regular expressions across multiple categories:

#### **Phishing Indicators**
- Urgency language (urgent, immediately, act now)
- Account manipulation tactics
- Suspicious calls-to-action
- Social engineering lures
- Brand impersonation
- Credential harvesting attempts
- Generic salutations

#### **Malicious Links**
- IP-based URLs
- URL shorteners (bit.ly, tinyurl, etc.)
- Suspicious TLDs (.ru, .cn, .tk, .xyz)
- Lookalike login pages
- Non-HTTPS links

#### **Spoofing Detection**
- Reply-To header analysis
- No-reply sender patterns
- Uncommon sender domains

#### **Malware Indicators**
- Executable file extensions
- Macro enablement requests
- Download/open prompts
- Document lures
- Ransomware keywords

#### **Spam Signals**
- Unsubscribe patterns
- Commercial solicitation
- Financial solicitation

### Severity Scoring

| Severity | Score | Use Case |
|----------|-------|----------|
| Critical | 40 pts | Immediate threat, active credential theft, malware |
| High | 20 pts | Strong malicious indicators, likely attack |
| Medium | 10 pts | Suspicious patterns, manual review needed |
| Low | 3 pts | Minor concerns, monitoring recommended |

### Risk Grading

| Grade | Score Range | Threat Level |
|-------|-------------|--------------|
| F | 60-100 | Critical Threat |
| D | 40-59 | High Risk |
| C | 20-39 | Medium Risk |
| B | 1-19 | Low Risk |
| A | 0 | Clean |

---

## 📱 Responsive Breakpoints

| Breakpoint | Width | Optimizations |
|------------|-------|---------------|
| Desktop | > 900px | Full layout, multi-column grids |
| Tablet | 720-900px | Adjusted grids, smaller fonts |
| Mobile | 480-720px | Single column, stacked elements |
| Small Mobile | < 480px | Compact interface, minimal text |

---

## ♿ Accessibility

ThreatLens follows WCAG 2.1 guidelines:

- ✅ Semantic HTML5 elements
- ✅ ARIA labels and roles
- ✅ Keyboard navigation support
- ✅ Screen reader compatible
- ✅ High contrast color scheme
- ✅ Descriptive link text
- ✅ Form labels and hints
- ✅ Focus indicators

---

## 🎯 Use Cases

### **Security Operations Center (SOC)**
- First-line email threat triage
- Quick threat assessment
- IOC extraction for SIEM integration
- Response action guidance

### **Incident Response Teams**
- Rapid email analysis during investigations
- Threat hunting based on indicators
- MITRE ATT&CK technique mapping

### **Security Awareness Training**
- Demonstrate phishing techniques
- Show real-world threat examples
- Educate users on email red flags

### **Penetration Testing**
- Test organization's email filtering
- Validate security awareness training effectiveness
- Create custom phishing samples

---

## 🔒 Security & Privacy

- ✅ **Client-side only**: All analysis happens in your browser
- ✅ **No data transmission**: Emails never leave your device
- ✅ **No tracking**: No analytics or external requests
- ✅ **No storage**: History cleared on browser close
- ✅ **Open source**: Fully auditable code

---

## 🛠️ Customization

### Adding Custom Indicators

Edit the `INDICATORS` object in `index.html`:

```javascript
const INDICATORS = {
  phishing: [
    { 
      re: /your-pattern-here/i, 
      label: "Your Indicator Name", 
      sev: "high" 
    },
    // Add more...
  ],
  // Add new categories...
};
```

### Adjusting Severity Scores

Modify the `SEV_SCORE` object:

```javascript
const SEV_SCORE = { 
  critical: 40, 
  high: 20, 
  medium: 10, 
  low: 3 
};
```

### Styling

All styles are in `style.css`. Customize CSS variables in `:root`:

```css
:root {
  --accent: #00c8ff;    /* Primary accent color */
  --bg: #060910;         /* Background color */
  /* Modify other variables... */
}
```

---

## 🚧 Limitations

- **Heuristic-based**: May produce false positives/negatives
- **No sandboxing**: Cannot execute attachments
- **No DNS/WHOIS queries**: Limited domain analysis
- **Client-side only**: No cloud-based threat intelligence
- **Pattern matching**: Sophisticated attacks may evade detection
- **No attachment analysis**: Only text/header analysis supported

### Recommended for:
✅ Quick initial triage  
✅ Educational purposes  
✅ Security awareness demos  
✅ IOC extraction  

### NOT recommended for:
❌ Production security gateway  
❌ Deep malware analysis  
❌ Live attachment scanning  
❌ Enterprise-grade threat detection  

---

## 🤝 Contributing

Contributions are welcome! Here's how:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Ideas for Contribution
- Add more threat indicators
- Improve detection accuracy
- Add new analysis features
- Enhance UI/UX
- Improve documentation
- Add unit tests
- Create additional sample emails

---

## 📝 Changelog

### Version 1.0.0 (February 2026)
- ✨ Initial release
- ✅ Separated CSS from HTML
- ✅ Fully responsive design (mobile, tablet, desktop)
- ✅ Enhanced accessibility features
- ✅ Improved user experience with helper text
- ✅ Form validation and better UX
- ✅ 6 sample emails for testing
- ✅ IOC extraction with copy functionality
- ✅ MITRE ATT&CK mapping
- ✅ Response action recommendations

---

## 📄 License

This project is licensed under the MIT License - free to use, modify, and distribute.

```
MIT License

Copyright (c) 2026 ThreatLens Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 🌟 Acknowledgments

- **MITRE ATT&CK Framework**: Technique mapping reference
- **Font Awesome Community**: Inspiration for icons
- **Security Community**: Best practices and threat indicators
- **Open Source Community**: Making security tools accessible

---

## 📞 Support

- 🐛 **Report bugs**: Open an issue on GitHub
- 💡 **Feature requests**: Submit via GitHub Issues
- 📧 **Questions**: Check existing issues or create a new one
- 📚 **Documentation**: This README and inline code comments

---

## 🎓 Educational Resources

Learn more about email security:

- [MITRE ATT&CK Framework](https://attack.mitre.org/)
- [OWASP Email Security](https://owasp.org/)
- [Anti-Phishing Working Group](https://apwg.org/)
- [SANS Email Security](https://www.sans.org/security-awareness-training/resources/email-security)

---

<div align="center">

**ThreatLens** - Illuminating Email Threats 🔦

Made with 💙 for the security community

[Report Bug](../../issues) · [Request Feature](../../issues) · [Documentation](#)

</div># ThreatLens
