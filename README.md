<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>G P Engineering | Engineering Consultancy & Asset Valuation</title>
    <meta name="description" content="Government Approved Chartered Engineering & Professional Consultancy Services by G P Engineering. Expert asset valuation, bank appraisal, and project management.">
    
    <!-- Scripts & Fonts -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/lucide@latest"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <style>
        body { font-family: 'Inter', sans-serif; scroll-behavior: smooth; }
        
        /* Custom Hero Background */
        .hero-gradient {
            background: linear-gradient(rgba(30, 58, 138, 0.85), rgba(21, 128, 61, 0.7)), 
                        url('https://images.unsplash.com/photo-1504307651254-35680f356dfd?auto=format&fit=crop&q=80');
            background-size: cover;
            background-position: center;
        }

        /* Floating WhatsApp Button */
        .whatsapp-float {
            position: fixed;
            bottom: 30px;
            right: 30px;
            background-color: #25d366;
            color: white;
            padding: 12px 20px;
            border-radius: 50px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
            display: flex;
            align-items: center;
            gap: 10px;
            z-index: 1000;
            transition: all 0.3s ease;
            text-decoration: none;
        }
        .whatsapp-float:hover { transform: scale(1.05); background-color: #128c7e; }

        /* Service Card Hover Effect */
        .service-card { transition: all 0.3s ease; }
        .service-card:hover { transform: translateY(-8px); box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.1); }

        /* Smooth Mobile Menu Animation */
        #mobile-menu { transition: max-height 0.3s ease-in-out; }
    </style>
</head>
<body class="bg-gray-50 text-gray-900">

    <!-- Navigation -->
    <nav class="bg-white shadow-md sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-20">
                <div class="flex items-center">
                    <div class="flex-shrink-0 flex items-center gap-3">
                        <div class="w-10 h-10 bg-blue-900 rounded-lg flex items-center justify-center">
                            <span class="text-white font-bold text-xl">GP</span>
                        </div>
                        <span class="text-2xl font-bold tracking-tight text-blue-900">G P ENGINEERING</span>
                    </div>
                </div>
                <!-- Desktop Links -->
                <div class="hidden md:flex items-center space-x-8">
                    <a href="#home" class="text-gray-700 hover:text-blue-900 font-medium">Home</a>
                    <a href="#about" class="text-gray-700 hover:text-blue-900 font-medium">About</a>
                    <a href="#services" class="text-gray-700 hover:text-blue-900 font-medium">Services</a>
                    <a href="#contact" class="bg-blue-900 text-white px-6 py-2 rounded-md hover:bg-blue-800 transition shadow-md">Contact Us</a>
                </div>
                <!-- Mobile Toggle -->
                <div class="md:hidden flex items-center">
                    <button id="mobile-menu-button" class="text-gray-700 p-2">
                        <i data-lucide="menu" id="menu-icon"></i>
                    </button>
                </div>
            </div>
        </div>
        <!-- Mobile Menu Items -->
        <div id="mobile-menu" class="hidden md:hidden bg-white border-t border-gray-100 overflow-hidden">
            <div class="px-4 pt-2 pb-6 space-y-1">
                <a href="#home" class="block px-3 py-3 text-base font-medium text-gray-700 border-b">Home</a>
                <a href="#about" class="block px-3 py-3 text-base font-medium text-gray-700 border-b">About</a>
                <a href="#services" class="block px-3 py-3 text-base font-medium text-gray-700 border-b">Services</a>
                <a href="#contact" class="block px-3 py-3 text-base font-bold text-blue-900">Contact Us</a>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <header id="home" class="hero-gradient relative py-24 md:py-48 text-white px-4">
        <div class="max-w-7xl mx-auto text-center relative z-10">
            <h1 class="text-4xl md:text-6xl font-extrabold mb-6 leading-tight">Your Partner in Engineering Excellence</h1>
            <p class="text-xl md:text-2xl mb-10 max-w-3xl mx-auto opacity-90 font-light leading-relaxed">
                Government-Approved Chartered Engineering & Professional Consultancy Services for Industries, Banks, and Financial Institutions.
            </p>
            <div class="flex flex-col md:flex-row justify-center gap-4">
                <a href="#contact" class="bg-white text-blue-900 font-bold px-8 py-4 rounded-lg shadow-xl hover:bg-blue-50 transition transform hover:-translate-y-1">Get Free Consultation</a>
                <a href="#services" class="border-2 border-white text-white font-bold px-8 py-4 rounded-lg hover:bg-white/10 transition backdrop-blur-sm">View Our Services</a>
            </div>
        </div>
        <!-- Background Overlay Pattern -->
        <div class="absolute inset-0 opacity-10 pointer-events-none" style="background-image: radial-gradient(circle, #fff 1px, transparent 1px); background-size: 30px 30px;"></div>
    </header>

    <!-- About Section -->
    <section id="about" class="py-20 px-4 bg-white">
        <div class="max-w-7xl mx-auto">
            <div class="grid md:grid-cols-2 gap-16 items-center">
                <div class="order-2 md:order-1">
                    <h2 class="text-blue-900 font-bold tracking-widest uppercase text-sm mb-4">Who We Are</h2>
                    <h3 class="text-3xl md:text-4xl font-bold mb-6 text-gray-800">Driving Industrial Growth and Nation Building</h3>
                    <p class="text-gray-600 mb-6 leading-relaxed text-lg">
                        G P Engineering is a premier engineering consultancy firm specializing in asset valuation, project management, and statutory compliance. We bridge the gap between technical engineering and financial viability, providing reports that are trusted by leading banks and government bodies.
                    </p>
                    <p class="text-gray-600 mb-8 leading-relaxed text-lg italic">
                        "Our commitment goes beyond simple consultancy; we aim to empower the industrial landscape with discipline and technical leadership."
                    </p>
                    <div class="inline-flex items-center gap-4 bg-blue-50 p-4 rounded-xl border border-blue-100">
                        <div class="bg-blue-900 p-2 rounded-full text-white">
                            <i data-lucide="check-circle" class="w-5 h-5"></i>
                        </div>
                        <div>
                            <p class="font-bold text-gray-800 leading-tight">Government Approved Engineer</p>
                            <p class="text-sm text-gray-500">Registered Chartered Engineering Services</p>
                        </div>
                    </div>
                </div>
                <div class="order-1 md:order-2 grid grid-cols-1 gap-6">
                    <div class="bg-blue-900 text-white p-8 rounded-2xl shadow-lg transform md:rotate-2">
                        <h4 class="text-xl font-bold mb-3 flex items-center gap-2">
                            <i data-lucide="eye" class="w-6 h-6"></i> Our Vision
                        </h4>
                        <p class="text-blue-100 font-light">To be a trusted engineering partner recognized for industrial excellence and technical integrity across the nation.</p>
                    </div>
                    <div class="bg-green-700 text-white p-8 rounded-2xl shadow-lg transform md:-rotate-1">
                        <h4 class="text-xl font-bold mb-3 flex items-center gap-2">
                            <i data-lucide="target" class="w-6 h-6"></i> Our Mission
                        </h4>
                        <p class="text-green-50 font-light">Empowering industries with rigorous technical knowledge and innovative leadership to ensure project success and financial security.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="services" class="py-24 bg-gray-100 px-4">
        <div class="max-w-7xl mx-auto text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-blue-900">Our Core Expertise</h2>
            <div class="w-24 h-1.5 bg-green-600 mx-auto mt-4 rounded-full"></div>
            <p class="text-gray-600 mt-6 max-w-2xl mx-auto text-lg">Specialized engineering solutions designed for high-stakes financial and industrial requirements.</p>
        </div>

        <div class="max-w-7xl mx-auto grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <!-- Asset Valuation -->
            <div class="service-card bg-white p-8 rounded-2xl shadow-sm border-b-8 border-blue-900">
                <div class="text-blue-900 mb-6 bg-blue-50 w-16 h-16 rounded-2xl flex items-center justify-center">
                    <i data-lucide="bar-chart-big" class="w-8 h-8"></i>
                </div>
                <h3 class="text-xl font-bold mb-4 text-gray-800">Asset Valuation</h3>
                <ul class="text-gray-600 space-y-3 text-sm">
                    <li class="flex items-start gap-2"><i data-lucide="chevron-right" class="w-4 h-4 text-green-600 mt-0.5"></i> Machinery Valuation</li>
                    <li class="flex items-start gap-2"><i data-lucide="chevron-right" class="w-4 h-4 text-green-600 mt-0.5"></i> Fixed Asset Assessment</li>
                    <li class="flex items-start gap-2"><i data-lucide="chevron-right" class="w-4 h-4 text-green-600 mt-0.5"></i> Bank Accepted Reports</li>
                    <li class="flex items-start gap-2"><i data-lucide="chevron-right" class="w-4 h-4 text-green-600 mt-0.5"></i> Industrial Appraisals</li>
                </ul>
            </div>

            <!-- Financial Documentation -->
            <div class="service-card bg-white p-8 rounded-2xl shadow-sm border-b-8 border-green-700">
                <div class="text-green-700 mb-6 bg-green-50 w-16 h-16 rounded-2xl flex items-center justify-center">
                    <i data-lucide="file-spreadsheet" class="w-8 h-8"></i>
                </div>
                <h3 class="text-xl font-bold mb-4 text-gray-800">Bank & Finance</h3>
                <ul class="text-gray-600 space-y-3 text-sm">
                    <li class="flex items-start gap-2"><i data-lucide="chevron-right" class="w-4 h-4 text-blue-900 mt-0.5"></i> Bank Loan Documentation</li>
                    <li class="flex items-start gap-2"><i data-lucide="chevron-right" class="w-4 h-4 text-blue-900 mt-0.5"></i> DPR & Feasibility Studies</li>
                    <li class="flex items-start gap-2"><i data-lucide="chevron-right" class="w-4 h-4 text-blue-900 mt-0.5"></i> Technical Due Diligence</li>
                    <li class="flex items-start gap-2"><i data-lucide="chevron-right" class="w-4 h-4 text-blue-900 mt-0.5"></i> Project Appraisals</li>
                </ul>
            </div>

            <!-- Project Management -->
            <div class="service-card bg-white p-8 rounded-2xl shadow-sm border-b-8 border-blue-900">
                <div class="text-blue-900 mb-6 bg-blue-50 w-16 h-16 rounded-2xl flex items-center justify-center">
                    <i data-lucide="settings" class="w-8 h-8"></i>
                </div>
                <h3 class="text-xl font-bold mb-4 text-gray-800">Project Services</h3>
                <ul class="text-gray-600 space-y-3 text-sm">
                    <li class="flex items-start gap-2"><i data-lucide="chevron-right" class="w-4 h-4 text-green-600 mt-0.5"></i> Project Planning</li>
                    <li class="flex items-start gap-2"><i data-lucide="chevron-right" class="w-4 h-4 text-green-600 mt-0.5"></i> Cost & Schedule Control</li>
                    <li class="flex items-start gap-2"><i data-lucide="chevron-right" class="w-4 h-4 text-green-600 mt-0.5"></i> Execution Support</li>
                    <li class="flex items-start gap-2"><i data-lucide="chevron-right" class="w-4 h-4 text-green-600 mt-0.5"></i> Commissioning</li>
                </ul>
            </div>

            <!-- Compliance -->
            <div class="service-card bg-white p-8 rounded-2xl shadow-sm border-b-8 border-green-700">
                <div class="text-green-700 mb-6 bg-green-50 w-16 h-16 rounded-2xl flex items-center justify-center">
                    <i data-lucide="gantt-chart" class="w-8 h-8"></i>
                </div>
                <h3 class="text-xl font-bold mb-4 text-gray-800">Statutory Liaison</h3>
                <ul class="text-gray-600 space-y-3 text-sm">
                    <li class="flex items-start gap-2"><i data-lucide="chevron-right" class="w-4 h-4 text-blue-900 mt-0.5"></i> GPCB Compliance</li>
                    <li class="flex items-start gap-2"><i data-lucide="chevron-right" class="w-4 h-4 text-blue-900 mt-0.5"></i> GIDC Liaison Services</li>
                    <li class="flex items-start gap-2"><i data-lucide="chevron-right" class="w-4 h-4 text-blue-900 mt-0.5"></i> Govt Approvals</li>
                    <li class="flex items-start gap-2"><i data-lucide="chevron-right" class="w-4 h-4 text-blue-900 mt-0.5"></i> Industrial Audits</li>
                </ul>
            </div>
        </div>
    </section>

    <!-- Why Choose Us -->
    <section class="py-24 px-4 bg-blue-900 text-white relative overflow-hidden">
        <div class="max-w-7xl mx-auto flex flex-col lg:flex-row items-center gap-16 relative z-10">
            <div class="lg:w-1/2">
                <h2 class="text-3xl md:text-5xl font-bold mb-8 leading-tight">Why Financial Institutions Trust Us</h2>
                <div class="space-y-8">
                    <div class="flex gap-5">
                        <div class="bg-white/10 p-4 rounded-xl flex-shrink-0 h-fit">
                            <i data-lucide="award" class="text-yellow-400"></i>
                        </div>
                        <div>
                            <h4 class="text-xl font-bold mb-2">Government Approved</h4>
                            <p class="text-blue-100 opacity-80">Reports signed by a registered Chartered Engineer with legal standing in Indian courts and banks.</p>
                        </div>
                    </div>
                    <div class="flex gap-5">
                        <div class="bg-white/10 p-4 rounded-xl flex-shrink-0 h-fit">
                            <i data-lucide="university" class="text-green-400"></i>
                        </div>
                        <div>
                            <h4 class="text-xl font-bold mb-2">Bank Accepted Reports</h4>
                            <p class="text-blue-100 opacity-80">Our documentation follows strict bank-standard templates, ensuring faster loan processing and appraisals.</p>
                        </div>
                    </div>
                    <div class="flex gap-5">
                        <div class="bg-white/10 p-4 rounded-xl flex-shrink-0 h-fit">
                            <i data-lucide="zap" class="text-blue-400"></i>
                        </div>
                        <div>
                            <h4 class="text-xl font-bold mb-2">Timely Project Delivery</h4>
                            <p class="text-blue-100 opacity-80">We maintain professional discipline in timelines, knowing that industrial delays impact financial health.</p>
                        </div>
                    </div>
                </div>
            </div>
            <div class="lg:w-1/2 w-full">
                <div class="grid grid-cols-2 gap-6">
                    <div class="bg-white/5 backdrop-blur-md p-10 rounded-3xl text-center border border-white/10">
                        <p class="text-5xl font-extrabold mb-2 text-white">15+</p>
                        <p class="text-xs font-bold uppercase tracking-widest text-blue-300">Years Experience</p>
                    </div>
                    <div class="bg-green-600 p-10 rounded-3xl text-center shadow-2xl">
                        <p class="text-5xl font-extrabold mb-2">500+</p>
                        <p class="text-xs font-bold uppercase tracking-widest text-green-100">Projects Handled</p>
                    </div>
                    <div class="bg-white/5 backdrop-blur-md p-10 rounded-3xl text-center border border-white/10 col-span-2">
                        <p class="text-2xl font-bold mb-2 text-white italic">Trusted by Nationalized & Private Banks</p>
                        <p class="text-sm text-blue-200">Serving Ahmedabad & Pan-India Industrial Hubs</p>
                    </div>
                </div>
            </div>
        </div>
        <!-- Decorative Circle -->
        <div class="absolute -top-24 -left-24 w-96 h-96 bg-blue-800 rounded-full opacity-20 blur-3xl"></div>
    </section>

    <!-- Work Process -->
    <section class="py-24 px-4 bg-white">
        <div class="max-w-7xl mx-auto">
            <div class="text-center mb-16">
                <h2 class="text-3xl font-bold text-gray-800">Our Workflow</h2>
                <p class="text-gray-500 mt-4 text-lg">A structured approach for reliable results</p>
            </div>
            <div class="grid md:grid-cols-4 gap-8 relative">
                <!-- Progress Line (Desktop) -->
                <div class="hidden md:block absolute top-12 left-0 w-full h-0.5 bg-gray-100 -z-10"></div>
                
                <div class="text-center">
                    <div class="w-20 h-20 bg-blue-900 text-white rounded-2xl flex items-center justify-center mx-auto mb-6 text-2xl font-bold shadow-lg shadow-blue-900/20">1</div>
                    <h4 class="font-bold text-lg mb-2">Planning</h4>
                    <p class="text-gray-500 text-sm px-4">Initial site visits, documentation collection, and objective setting.</p>
                </div>
                <div class="text-center">
                    <div class="w-20 h-20 bg-blue-900 text-white rounded-2xl flex items-center justify-center mx-auto mb-6 text-2xl font-bold shadow-lg shadow-blue-900/20">2</div>
                    <h4 class="font-bold text-lg mb-2">Analysis</h4>
                    <p class="text-gray-500 text-sm px-4">Technical valuation, market analysis, and cost estimation.</p>
                </div>
                <div class="text-center">
                    <div class="w-20 h-20 bg-blue-900 text-white rounded-2xl flex items-center justify-center mx-auto mb-6 text-2xl font-bold shadow-lg shadow-blue-900/20">3</div>
                    <h4 class="font-bold text-lg mb-2">Execution</h4>
                    <p class="text-gray-500 text-sm px-4">Drafting reports, statutory liaison, and compliance checks.</p>
                </div>
                <div class="text-center">
                    <div class="w-20 h-20 bg-blue-900 text-white rounded-2xl flex items-center justify-center mx-auto mb-6 text-2xl font-bold shadow-lg shadow-blue-900/20">4</div>
                    <h4 class="font-bold text-lg mb-2">Completion</h4>
                    <p class="text-gray-500 text-sm px-4">Final certified report submission and project handover.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-24 px-4 bg-gray-50">
        <div class="max-w-7xl mx-auto grid lg:grid-cols-2 gap-16">
            <div>
                <h2 class="text-3xl font-bold text-blue-900 mb-8">Consult with Our Principal Engineer</h2>
                <div class="space-y-10">
                    <div class="flex items-start gap-5">
                        <div class="bg-white p-4 rounded-2xl text-blue-900 shadow-sm">
                            <i data-lucide="user-cog" class="w-6 h-6"></i>
                        </div>
                        <div>
                            <p class="text-sm text-gray-500 font-bold uppercase tracking-wider mb-1">Principal Consultant</p>
                            <p class="text-2xl font-bold text-gray-800">Gautam Prajapati</p>
                        </div>
                    </div>
                    <div class="flex items-start gap-5">
                        <div class="bg-white p-4 rounded-2xl text-blue-900 shadow-sm">
                            <i data-lucide="phone-call" class="w-6 h-6"></i>
                        </div>
                        <div>
                            <p class="text-sm text-gray-500 font-bold uppercase tracking-wider mb-1">Call for Appointment</p>
                            <a href="tel:+919054632523" class="text-2xl font-bold text-blue-900 hover:underline">+91 90546 32523</a>
                        </div>
                    </div>
                    <div class="flex items-start gap-5">
                        <div class="bg-white p-4 rounded-2xl text-blue-900 shadow-sm">
                            <i data-lucide="mail-search" class="w-6 h-6"></i>
                        </div>
                        <div>
                            <p class="text-sm text-gray-500 font-bold uppercase tracking-wider mb-1">Email Enquiries</p>
                            <a href="mailto:gautam1980.prajapati@gmail.com" class="text-lg md:text-xl font-bold text-blue-900 break-all hover:underline">gautam1980.prajapati@gmail.com</a>
                        </div>
                    </div>
                    <!-- Map Placeholder -->
                    <div class="rounded-3xl overflow-hidden shadow-2xl border-4 border-white h-64 grayscale hover:grayscale-0 transition-all duration-500">
                        <iframe 
                            src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d117397.6413280808!2d72.5029413233898!3d23.020181763155792!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x395e848aba5bd449%3A0x4fccd1170affdf2!2sAhmedabad%2C%20Gujarat!5e0!3m2!1sen!2sin!4v1700000000000!5m2!1sen!2sin" 
                            width="100%" height="100%" style="border:0;" allowfullscreen="" loading="lazy">
                        </iframe>
                    </div>
                </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-white p-8 md:p-12 rounded-[2.5rem] shadow-2xl relative">
                <div class="absolute -top-6 -right-6 bg-green-600 text-white p-4 rounded-2xl shadow-xl">
                    <i data-lucide="message-square" class="w-8 h-8"></i>
                </div>
                <h3 class="text-2xl font-bold mb-8 text-gray-800">Quick Inquiry</h3>
                <form class="space-y-5" onsubmit="event.preventDefault(); alert('Thank you, Bhushan. Your inquiry for G P Engineering has been sent.');">
                    <div class="grid md:grid-cols-2 gap-5">
                        <div>
                            <label class="block text-xs font-bold text-gray-400 uppercase tracking-widest mb-2">Name</label>
                            <input type="text" required class="w-full px-5 py-4 rounded-xl bg-gray-50 border-none focus:ring-2 focus:ring-blue-900 outline-none" placeholder="Enter Full Name">
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-gray-400 uppercase tracking-widest mb-2">Phone</label>
                            <input type="tel" required class="w-full px-5 py-4 rounded-xl bg-gray-50 border-none focus:ring-2 focus:ring-blue-900 outline-none" placeholder="+91 ...">
                        </div>
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-gray-400 uppercase tracking-widest mb-2">Service Required</label>
                        <select class="w-full px-5 py-4 rounded-xl bg-gray-50 border-none focus:ring-2 focus:ring-blue-900 outline-none appearance-none">
                            <option>Asset / Machinery Valuation</option>
                            <option>Bank Loan Documentation</option>
                            <option>Technical Due Diligence</option>
                            <option>Liaison & Compliance</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-gray-400 uppercase tracking-widest mb-2">Requirement Details</label>
                        <textarea rows="4" class="w-full px-5 py-4 rounded-xl bg-gray-50 border-none focus:ring-2 focus:ring-blue-900 outline-none" placeholder="How can we assist you?"></textarea>
                    </div>
                    <button type="submit" class="w-full bg-blue-900 text-white font-bold py-5 rounded-xl hover:bg-blue-800 transition transform active:scale-95 shadow-xl shadow-blue-900/20 text-lg">
                        Submit Enquiry
                    </button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-400 py-16 px-4">
        <div class="max-w-7xl mx-auto grid md:grid-cols-4 gap-12">
            <div class="col-span-2">
                <div class="flex items-center gap-3 mb-6">
                    <div class="w-10 h-10 bg-blue-600 rounded-lg flex items-center justify-center">
                        <span class="text-white font-bold">GP</span>
                    </div>
                    <span class="text-2xl font-bold text-white tracking-tight">G P ENGINEERING</span>
                </div>
                <p class="max-w-md leading-relaxed">Expert Government-Approved engineering consultancy providing asset valuation, project management, and statutory liaison for over 15 years.</p>
                <div class="mt-8 flex gap-4">
                    <a href="#" class="w-10 h-10 bg-gray-800 rounded-full flex items-center justify-center hover:bg-blue-600 hover:text-white transition"><i data-lucide="linkedin" class="w-5 h-5"></i></a>
                    <a href="#" class="w-10 h-10 bg-gray-800 rounded-full flex items-center justify-center hover:bg-blue-600 hover:text-white transition"><i data-lucide="facebook" class="w-5 h-5"></i></a>
                    <a href="#" class="w-10 h-10 bg-gray-800 rounded-full flex items-center justify-center hover:bg-blue-600 hover:text-white transition"><i data-lucide="instagram" class="w-5 h-5"></i></a>
                </div>
            </div>
            <div>
                <h4 class="text-white font-bold mb-6 uppercase tracking-widest text-sm">Services</h4>
                <ul class="space-y-4">
                    <li><a href="#" class="hover:text-blue-400">Valuation Reports</a></li>
                    <li><a href="#" class="hover:text-blue-400">Bank Appraisals</a></li>
                    <li><a href="#" class="hover:text-blue-400">GIDC Liaison</a></li>
                    <li><a href="#" class="hover:text-blue-400">Project Planning</a></li>
                </ul>
            </div>
            <div>
                <h4 class="text-white font-bold mb-6 uppercase tracking-widest text-sm">Principal Office</h4>
                <p class="mb-2">Ahmedabad, Gujarat</p>
                <p class="mb-4">India - 380001</p>
                <p class="font-bold text-white">+91 90546 32523</p>
                <a href="#" class="inline-block mt-4 text-blue-400 hover:underline flex items-center gap-2">
                    <i data-lucide="file-down" class="w-4 h-4"></i> Company Profile (PDF)
                </a>
            </div>
        </div>
        <div class="max-w-7xl mx-auto mt-16 pt-8 border-t border-gray-800 text-center text-sm">
            <p>&copy; 2024 G P Engineering. All Rights Reserved. Designed for Professional Excellence.</p>
        </div>
    </footer>

    <!-- Floating WhatsApp -->
    <a href="https://wa.me/919054632523" target="_blank" class="whatsapp-float">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M.057 24l1.687-6.163c-1.041-1.804-1.588-3.845-1.587-5.946.003-6.556 5.338-11.891 11.893-11.891 3.181.001 6.167 1.24 8.413 3.488 2.245 2.248 3.481 5.236 3.48 8.414-.003 6.557-5.338 11.892-11.893 11.892-1.99-.001-3.951-.5-5.688-1.448l-6.305 1.654zm6.597-3.807c1.676.995 3.276 1.591 5.392 1.592 5.448 0 9.886-4.438 9.889-9.886.002-5.462-4.415-9.89-9.881-9.892-5.452 0-9.887 4.434-9.889 9.884-.001 2.225.651 3.891 1.746 5.634l-.999 3.648 3.742-.981zm11.387-5.464c-.074-.124-.272-.198-.57-.347-.297-.149-1.758-.868-2.031-.967-.272-.099-.47-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.074-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.76-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413z"/></svg>
        <span class="font-bold hidden md:inline">WhatsApp Us</span>
    </a>

    <script>
        // Initialize Icons
        lucide.createIcons();

        // Mobile Menu Toggle
        const menuBtn = document.getElementById('mobile-menu-button');
        const mobileMenu = document.getElementById('mobile-menu');
        const menuIcon = document.getElementById('menu-icon');

        menuBtn.addEventListener('click', () => {
            const isHidden = mobileMenu.classList.toggle('hidden');
            // Update icon
            if (isHidden) {
                menuIcon.setAttribute('data-lucide', 'menu');
            } else {
                menuIcon.setAttribute('data-lucide', 'x');
            }
            lucide.createIcons();
        });

        // Close menu on click
        document.querySelectorAll('#mobile-menu a').forEach(link => {
            link.addEventListener('click', () => {
                mobileMenu.classList.add('hidden');
                menuIcon.setAttribute('data-lucide', 'menu');
                lucide.createIcons();
            });
        });

        // Form Submission visual (Simulated)
        function handleSubmit(event) {
            event.preventDefault();
            // In a real scenario, you would use fetch() to send data to a backend
        }
    </script>
</body>
</html>
