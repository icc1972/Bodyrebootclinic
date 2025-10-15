# Bodyrebootclinic
Weight Loss Program Clinic
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SlimChennai - Weight Loss Program</title>
    <link rel="icon" type="image/x-icon" href="/static/favicon.ico">
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#3b82f6',
                        secondary: '#6366f1',
                    }
                }
            }
        }
    </script>
    <script src="https://unpkg.com/feather-icons"></script>
    <script src="https://cdn.jsdelivr.net/npm/feather-icons/dist/feather.min.js"></script>
    <style>
        .hero-pattern {
            background-image: url('http://static.photos/wellness/1200x630/42');
            background-size: cover;
            background-position: center;
        }
        .transition-slow {
            transition: all 0.5s ease;
        }
    </style>
</head>
<body class="font-sans bg-gray-50">
    <!-- Navigation -->
    <nav class="bg-white shadow-lg sticky top-0 z-50">
        <div class="container mx-auto px-4 py-3">
            <div class="flex justify-between items-center">
                <div class="flex items-center space-x-2">
                    <i data-feather="activity" class="text-primary h-8 w-8"></i>
                    <span class="text-xl font-bold text-primary">SlimChennai</span>
                </div>
                <div class="hidden md:flex space-x-8">
                    <a href="index.html" class="text-primary font-medium border-b-2 border-primary pb-1">Home</a>
                    <a href="programs.html" class="text-gray-600 hover:text-primary transition-slow">Programs</a>
                    <a href="doctors.html" class="text-gray-600 hover:text-primary transition-slow">Doctors</a>
                    <a href="success.html" class="text-gray-600 hover:text-primary transition-slow">Success Stories</a>
                    <a href="contact.html" class="text-gray-600 hover:text-primary transition-slow">Contact</a>
                </div>
                <button class="md:hidden focus:outline-none" id="menu-toggle">
                    <i data-feather="menu" class="h-6 w-6"></i>
                </button>
            </div>
            <!-- Mobile menu -->
            <div class="md:hidden hidden flex-col mt-4 space-y-2" id="mobile-menu">
                <a href="index.html" class="px-3 py-2 bg-blue-50 text-primary rounded">Home</a>
                <a href="programs.html" class="px-3 py-2 hover:bg-blue-50 rounded">Programs</a>
                <a href="doctors.html" class="px-3 py-2 hover:bg-blue-50 rounded">Doctors</a>
                <a href="success.html" class="px-3 py-2 hover:bg-blue-50 rounded">Success Stories</a>
                <a href="contact.html" class="px-3 py-2 hover:bg-blue-50 rounded">Contact</a>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero-pattern text-white py-20 md:py-32 relative">
        <div class="absolute inset-0 bg-primary opacity-70"></div>
        <div class="container mx-auto px-4 relative z-10">
            <div class="max-w-2xl">
                <h1 class="text-4xl md:text-5xl font-bold mb-4">Transform Your Life in Chennai</h1>
                <p class="text-xl mb-8">Medically supervised weight loss programs designed for permanent results</p>
                <div class="flex flex-col sm:flex-row space-y-3 sm:space-y-0 sm:space-x-4">
                    <a href="contact.html" class="bg-white text-primary font-bold px-6 py-3 rounded-lg shadow-lg hover:bg-gray-100 transition-slow text-center">Book Consultation</a>
                    <a href="programs.html" class="bg-secondary text-white font-bold px-6 py-3 rounded-lg shadow-lg hover:bg-indigo-600 transition-slow text-center">View Programs</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Features Section -->
    <section class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold text-center mb-12 text-gray-800">Why Choose Our Program?</h2>
            <div class="grid md:grid-cols-3 gap-8">
                <div class="bg-gray-50 p-6 rounded-xl shadow-md hover:shadow-lg transition-slow">
                    <div class="bg-primary bg-opacity-10 w-16 h-16 rounded-full flex items-center justify-center mb-4">
                        <i data-feather="shield" class="text-primary h-8 w-8"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-2 text-gray-800">Medical Supervision</h3>
                    <p class="text-gray-600">Our programs are designed and monitored by certified medical professionals.</p>
                </div>
                <div class="bg-gray-50 p-6 rounded-xl shadow-md hover:shadow-lg transition-slow">
                    <div class="bg-primary bg-opacity-10 w-16 h-16 rounded-full flex items-center justify-center mb-4">
                        <i data-feather="users" class="text-primary h-8 w-8"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-2 text-gray-800">Personalized Plans</h3>
                    <p class="text-gray-600">Customized weight loss solutions based on your body type and health conditions.</p>
                </div>
                <div class="bg-gray-50 p-6 rounded-xl shadow-md hover:shadow-lg transition-slow">
                    <div class="bg-primary bg-opacity-10 w-16 h-16 rounded-full flex items-center justify-center mb-4">
                        <i data-feather="trending-up" class="text-primary h-8 w-8"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-2 text-gray-800">Sustainable Results</h3>
                    <p class="text-gray-600">We focus on lifestyle changes that help you maintain your ideal weight long-term.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Programs Preview -->
    <section class="py-16 bg-gray-50">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold text-center mb-12 text-gray-800">Our Weight Loss Programs</h2>
            <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
                <div class="bg-white rounded-xl overflow-hidden shadow-md hover:shadow-lg transition-slow">
                    <img src="http://static.photos/medical/640x360/101" alt="Metabolic Program" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-bold mb-2 text-gray-800">Metabolic Reset</h3>
                        <p class="text-gray-600 mb-4">Boost your metabolism with our scientifically designed program.</p>
                        <a href="programs.html#metabolic" class="text-primary font-medium hover:underline">Learn More →</a>
                    </div>
                </div>
                <div class="bg-white rounded-xl overflow-hidden shadow-md hover:shadow-lg transition-slow">
                    <img src="http://static.photos/food/640x360/102" alt="Diet Program" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-bold mb-2 text-gray-800">Indian Diet Plan</h3>
                        <p class="text-gray-600 mb-4">Weight loss with traditional Indian foods you love.</p>
                        <a href="programs.html#diet" class="text-primary font-medium hover:underline">Learn More →</a>
                    </div>
                </div>
                <div class="bg-white rounded-xl overflow-hidden shadow-md hover:shadow-lg transition-slow">
                    <img src="http://static.photos/sport/640x360/103" alt="Fitness Program" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-bold mb-2 text-gray-800">Gentle Fitness</h3>
                        <p class="text-gray-600 mb-4">Exercise routines tailored for all fitness levels.</p>
                        <a href="programs.html#fitness" class="text-primary font-medium hover:underline">Learn More →</a>
                    </div>
                </div>
            </div>
            <div class="text-center mt-10">
                <a href="programs.html" class="inline-block bg-primary text-white font-bold px-6 py-3 rounded-lg shadow-lg hover:bg-blue-600 transition-slow">View All Programs</a>
            </div>
        </div>
    </section>

    <!-- Testimonial Preview -->
    <section class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold text-center mb-12 text-gray-800">Success Stories</h2>
            <div class="max-w-3xl mx-auto">
                <div class="bg-gray-50 p-8 rounded-xl shadow-md mb-6">
                    <div class="flex items-center mb-4">
                        <img src="http://static.photos/people/200x200/201" alt="Patient" class="w-16 h-16 rounded-full object-cover mr-4">
                        <div>
                            <h4 class="font-bold text-gray-800">Rajesh Kumar</h4>
                            <p class="text-gray-600">Lost 18kg in 4 months</p>
                        </div>
                    </div>
                    <p class="text-gray-700">"The metabolic program changed my life. I never thought I could lose weight while still enjoying my favorite South Indian foods!"</p>
                </div>
                <div class="text-center">
                    <a href="success.html" class="inline-block text-primary font-medium hover:underline">View More Success Stories →</a>
                </div>
            </div>
        </div>
    </section>

    <!-- CTA Section -->
    <section class="py-16 bg-primary text-white">
        <div class="container mx-auto px-4 text-center">
            <h2 class="text-3xl font-bold mb-6">Ready to Start Your Weight Loss Journey?</h2>
            <p class="text-xl mb-8 max-w-2xl mx-auto">Our medical team in Chennai is ready to help you achieve your health goals.</p>
            <a href="contact.html" class="inline-block bg-white text-primary font-bold px-8 py-3 rounded-lg shadow-lg hover:bg-gray-100 transition-slow">Book Your First Consultation</a>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-800 text-white py-12">
        <div class="container mx-auto px-4">
            <div class="grid md:grid-cols-4 gap-8">
                <div>
                    <div class="flex items-center space-x-2 mb-4">
                        <i data-feather="activity" class="text-primary h-8 w-8"></i>
                        <span class="text-xl font-bold">SlimChennai</span>
                    </div>
                    <p class="text-gray-400">Medically supervised weight loss programs in Chennai since 2015.</p>
                </div>
                <div>
                    <h4 class="text-lg font-bold mb-4">Quick Links</h4>
                    <ul class="space-y-2">
                        <li><a href="index.html" class="text-gray-400 hover:text-white transition-slow">Home</a></li>
                        <li><a href="programs.html" class="text-gray-400 hover:text-white transition-slow">Programs</a></li>
                        <li><a href="doctors.html" class="text-gray-400 hover:text-white transition-slow">Our Doctors</a></li>
                        <li><a href="success.html" class="text-gray-400 hover:text-white transition-slow">Success Stories</a></li>
                    </ul>
                </div>
                <div>
                    <h4 class="text-lg font-bold mb-4">Contact</h4>
                    <ul class="space-y-2">
                        <li class="flex items-center">
                            <i data-feather="map-pin" class="mr-2 h-4 w-4"></i>
                            <span class="text-gray-400">No. 12, Health Street, Chennai</span>
                        </li>
                        <li class="flex items-center">
                            <i data-feather="phone" class="mr-2 h-4 w-4"></i>
                            <span class="text-gray-400">+91 98765 43210</span>
                        </li>
                        <li class="flex items-center">
                            <i data-feather="mail" class="mr-2 h-4 w-4"></i>
                            <span class="text-gray-400">info@slimchennai.com</span>
                        </li>
                    </ul>
                </div>
                <div>
                    <h4 class="text-lg font-bold mb-4">Follow Us</h4>
                    <div class="flex space-x-4">
                        <a href="#" class="text-gray-400 hover:text-white transition-slow"><i data-feather="facebook"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white transition-slow"><i data-feather="instagram"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white transition-slow"><i data-feather="twitter"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white transition-slow"><i data-feather="youtube"></i></a>
                    </div>
                    <div class="mt-4">
                        <a href="contact.html" class="inline-block bg-primary text-white font-bold px-4 py-2 rounded-lg hover:bg-blue-600 transition-slow">Contact Us</a>
                    </div>
                </div>
            </div>
            <div class="border-t border-gray-700 mt-8 pt-8 text-center text-gray-400">
                <p>© 2023 SlimChennai. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <script>
        // Mobile menu toggle
        document.getElementById('menu-toggle').addEventListener('click', function() {
            const menu = document.getElementById('mobile-menu');
            menu.classList.toggle('hidden');
            menu.classList.toggle('flex');
        });

        // Feather icons
        feather.replace();
    </script>
</body>
</html>
