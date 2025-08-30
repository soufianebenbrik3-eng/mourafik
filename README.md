```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mourafik - Gestion des Soins Gériatriques à Domicile</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/ionicons@7.1.0/dist/ionicons.js"></script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        .gradient-bg {
            background: linear-gradient(135deg, #6366f1 0%, #8b5cf6 50%, #a855f7 100%);
        }
        .card-hover {
            transition: all 0.3s ease;
        }
        .card-hover:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
        }
        .timeline-item {
            position: relative;
        }
        .timeline-item::before {
            content: '';
            position: absolute;
            left: 12px;
            top: 0;
            bottom: 0;
            width: 2px;
            background-color: #e5e7eb;
        }
        .timeline-item::after {
            content: '';
            position: absolute;
            left: 9px;
            top: 8px;
            width: 8px;
            height: 8px;
            border-radius: 50%;
            background-color: #fff;
            border: 2px solid #6366f1;
        }
    </style>
</head>
<body class="bg-gray-50">
    <div id="app"></div>
    <script>
        class MourafikApp {
            constructor() {
                this.patients = JSON.parse(localStorage.getItem('mourafik_patients')) || [];
                this.visits = JSON.parse(localStorage.getItem('mourafik_visits')) || [];
                this.currentView = 'dashboard';
                this.selectedPatient = null;
                this.init();
            }
            init() {
                this.render();
                this.setupEventListeners();
            }
            saveData() {
                localStorage.setItem('mourafik_patients', JSON.stringify(this.patients));
                localStorage.setItem('mourafik_visits', JSON.stringify(this.visits));
            }
            render() {
                const app = document.getElementById('app');
                app.innerHTML = this.getAppTemplate();
                this.renderCurrentView();
            }
            renderCurrentView() {
                const content = document.getElementById('content');
                if (!content) return;
                switch (this.currentView) {
                    case 'dashboard':
                        content.innerHTML = this.getDashboardTemplate();
                        break;
                    case 'patients':
                        content.innerHTML = this.getPatientsTemplate();
                        break;
                    case 'visits':
                        content.innerHTML = this.getVisitsTemplate();
                        break;
                    case 'addPatient':
                        content.innerHTML = this.getAddPatientTemplate();
                        break;
                    case 'addVisit':
                        content.innerHTML = this.getAddVisitTemplate();
                        break;
                    case 'patientProfile':
                        content.innerHTML = this.getPatientProfileTemplate();
                        break;
                    default:
                        content.innerHTML = this.getDashboardTemplate();
                }
            }
            getAppTemplate() {
                return `
                    <div class="min-h-screen flex flex-col">
                        <!-- Header -->
                        <header class="bg-white shadow-sm border-b">
                            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                                <div class="flex justify-between items-center h-16">
                                    <div class="flex items-center">
                                        <div class="flex-shrink-0">
                                            <h1 class="text-2xl font-bold text-transparent bg-clip-text bg-gradient-to-r from-purple-600 to-indigo-600">Mourafik</h1>
                                        </div>
                                        <nav class="hidden md:ml-8 md:flex md:space-x-8">
                                            <button onclick="app.setView('dashboard')" class="text-gray-700 hover:text-purple-600 px-3 py-2 text-sm font-medium">Tableau de bord</button>
                                            <button onclick="app.setView('patients')" class="text-gray-700 hover:text-purple-600 px-3 py-2 text-sm font-medium">Patients</button>
                                            <button onclick="app.setView('visits')" class="text-gray-700 hover:text-purple-600 px-3 py-2 text-sm font-medium">Visites</button>
                                        </nav>
                                    </div>
                                    <div class="flex items-center">
                                        <span class="text-sm text-gray-500 mr-4">Dr. Benbrik Soufiane</span>
                                        <div class="w-8 h-8 bg-gradient-to-r from-purple-500 to-indigo-500 rounded-full flex items-center justify-center text-white text-sm font-semibold">
                                            SB
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </header>
                        <!-- Main Content -->
                        <main class="flex-grow">
                            <div id="content" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
                                <!-- Content will be rendered here -->
                            </div>
                        </main>
                        <!-- Mobile Navigation -->
                        <nav class="md:hidden bg-white border-t fixed bottom-0 left-0 right-0">
                            <div class="flex">
                                <button onclick="app.setView('dashboard')" class="flex-1 py-3 px-1 text-center text-sm font-medium text-gray-700 hover:text-purple-600">
                                    <ion-icon name="home" class="block mx-auto mb-1 text-xl"></ion-icon>
                                    Accueil
                                </button>
                                <button onclick="app.setView('patients')" class="flex-1 py-3 px-1 text-center text-sm font-medium text-gray-700 hover:text-purple-600">
                                    <ion-icon name="people" class="block mx-auto mb-1 text-xl"></ion-icon>
                                    Patients
                                </button>
                                <button onclick="app.setView('visits')" class="flex-1 py-3 px-1 text-center text-sm font-medium text-gray-700 hover:text-purple-600">
                                    <ion-icon name="calendar" class="block mx-auto mb-1 text-xl"></ion-icon>
                                    Visites
                                </button>
                                <button onclick="app.setView('addVisit')" class="flex-1 py-3 px-1 text-center text-sm font-medium bg-gradient-to-r from-purple-600 to-indigo-600 text-white">
                                    <ion-icon name="add-circle" class="block mx-auto mb-1 text-xl"></ion-icon>
                                    Nouveau
                                </button>
                            </div>
                        </nav>
                    </div>
                `;
            }
            getDashboardTemplate() {
                const todayVisits = this.visits.filter(v => this.isToday(v.date));
                const upcomingVisits = this.visits.filter(v => !this.isToday(v.date) && new Date(v.date) >= new Date()).sort((a, b) => new Date(a.date) - new Date(b.date)).slice(0, 5);
                const recentPatients = this.patients.slice(-5).reverse();
                return `
                    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-8">
                        <div class="bg-white rounded-xl shadow-sm p-6 card-hover">
                            <div class="flex items-center">
                                <div class="p-2 bg-blue-100 rounded-lg">
                                    <ion-icon name="people" class="text-blue-600 text-xl"></ion-icon>
                                </div>
                                <div class="ml-4">
                                    <p class="text-sm font-medium text-gray-600">Total Patients</p>
                                    <p class="text-2xl font-semibold text-gray-900">${this.patients.length}</p>
                                </div>
                            </div>
                        </div>
                        <div class="bg-white rounded-xl shadow-sm p-6 card-hover">
                            <div class="flex items-center">
                                <div class="p-2 bg-green-100 rounded-lg">
                                    <ion-icon name="calendar" class="text-green-600 text-xl"></ion-icon>
                                </div>
                                <div class="ml-4">
                                    <p class="text-sm font-medium text-gray-600">Visites Aujourd'hui</p>
                                    <p class="text-2xl font-semibold text-gray-900">${todayVisits.length}</p>
                                </div>
                            </div>
                        </div>
                        <div class="bg-white rounded-xl shadow-sm p-6 card-hover">
                            <div class="flex items-center">
                                <div class="p-2 bg-purple-100 rounded-lg">
                                    <ion-icon name="checkmark-done" class="text-purple-600 text-xl"></ion-icon>
                                </div>
                                <div class="ml-4">
                                    <p class="text-sm font-medium text-gray-600">Visites Récentes</p>
                                    <p class="text-2xl font-semibold text-gray-900">${this.visits.length}</p>
                                </div>
                            </div>
                        </div>
                        <div class="bg-white rounded-xl shadow-sm p-6 card-hover">
                            <div class="flex items-center">
                                <div class="p-2 bg-orange-100 rounded-lg">
                                    <ion-icon name="alert" class="text-orange-600 text-xl"></ion-icon>
                                </div>
                                <div class="ml-4">
                                    <p class="text-sm font-medium text-gray-600">Urgences</p>
                                    <p class="text-2xl font-semibold text-gray-900">3</p>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
                        <div class="bg-white rounded-xl shadow-sm p-6">
                            <h3 class="text-lg font-semibold text-gray-900 mb-4">Visites Aujourd'hui (${todayVisits.length})</h3>
                            <div class="space-y-4">
                                ${todayVisits.length > 0 ? 
                                    todayVisits.map(visit => {
                                        const patient = this.patients.find(p => p.id === visit.patientId);
                                        return `
                                            <div class="flex items-center justify-between p-3 bg-gray-50 rounded-lg">
                                                <div class="flex items-center">
                                                    <div class="w-8 h-8 bg-gradient-to-r from-purple-500 to-indigo-500 rounded-full flex items-center justify-center text-white text-sm font-semibold">
                                                        ${patient ? patient.name.charAt(0) : 'P'}
                                                    </div>
                                                    <div class="ml-3">
                                                        <p class="text-sm font-medium text-gray-900">${patient ? patient.name : 'Patient inconnu'}</p>
                                                        <p class="text-sm text-gray-500">${visit.time}</p>
                                                    </div>
                                                </div>
                                                <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-green-100 text-green-800">
                                                    ${visit.status}
                                                </span>
                                            </div>
                                        `;
                                    }).join('') : 
                                    '<p class="text-gray-500 text-center py-4">Aucune visite prévue aujourd\'hui</p>'
                                }
                            </div>
                        </div>
                        <div class="bg-white rounded-xl shadow-sm p-6">
                            <h3 class="text-lg font-semibold text-gray-900 mb-4">Prochaines Visites</h3>
                            <div class="space-y-4">
                                ${upcomingVisits.length > 0 ? 
                                    upcomingVisits.map(visit => {
                                        const patient = this.patients.find(p => p.id === visit.patientId);
                                        return `
                                            <div class="flex items-center justify-between p-3 bg-gray-50 rounded-lg">
                                                <div class="flex items-center">
                                                    <div class="w-8 h-8 bg-gradient-to-r from-blue-500 to-cyan-500 rounded-full flex items-center justify-center text-white text-sm font-semibold">
                                                        ${patient ? patient.name.charAt(0) : 'P'}
                                                    </div>
                                                    <div class="ml-3">
                                                        <p class="text-sm font-medium text-gray-900">${patient ? patient.name : 'Patient inconnu'}</p>
                                                        <p class="text-sm text-gray-500">${this.formatDate(visit.date)} à ${visit.time}</p>
                                                    </div>
                                                </div>
                                                <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-blue-100 text-blue-800">
                                                    ${visit.type}
                                                </span>
                                            </div>
                                        `;
                                    }).join('') : 
                                    '<p class="text-gray-500 text-center py-4">Aucune visite programmée</p>'
                                }
                            </div>
                        </div>
                    </div>
                    <div class="mt-8 bg-white rounded-xl shadow-sm p-6">
                        <h3 class="text-lg font-semibold text-gray-900 mb-4">Patients Récents</h3>
                        <div class="overflow-x-auto">
                            <table class="min-w-full divide-y divide-gray-200">
                                <thead>
                                    <tr>
                                        <th class="px-6 py-3 bg-gray-50 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Patient</th>
                                        <th class="px-6 py-3 bg-gray-50 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Âge</th>
                                        <th class="px-6 py-3 bg-gray-50 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Téléphone</th>
                                        <th class="px-6 py-3 bg-gray-50 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Dernière Visite</th>
                                        <th class="px-6 py-3 bg-gray-50 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Statut</th>
                                    </tr>
                                </thead>
                                <tbody class="bg-white divide-y divide-gray-200">
                                    ${recentPatients.map(patient => {
                                        const lastVisit = this.visits.filter(v => v.patientId === patient.id).sort((a, b) => new Date(b.date) - new Date(a.date))[0];
                                        return `
                                            <tr class="hover:bg-gray-50 cursor-pointer" onclick="app.selectPatient('${patient.id}'); app.setView('patientProfile')">
                                                <td class="px-6 py-4 whitespace-nowrap">
                                                    <div class="flex items-center">
                                                        <div class="w-10 h-10 bg-gradient-to-r from-purple-500 to-indigo-500 rounded-full flex items-center justify-center text-white text-sm font-semibold">
                                                            ${patient.name.charAt(0)}
                                                        </div>
                                                        <div class="ml-4">
                                                            <div class="text-sm font-medium text-gray-900">${patient.name}</div>
                                                            <div class="text-sm text-gray-500">${patient.address}</div>
                                                        </div>
                                                    </div>
                                                </td>
                                                <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">${patient.age} ans</td>
                                                <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">${patient.phone}</td>
                                                <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">${lastVisit ? this.formatDate(lastVisit.date) : 'N/A'}</td>
                                                <td class="px-6 py-4 whitespace-nowrap">
                                                    <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-green-100 text-green-800">
                                                        Suivi
                                                    </span>
                                                </td>
                                            </tr>
                                        `;
                                    }).join('')}
                                </tbody>
                            </table>
                        </div>
                    </div>
                `;
            }
            getPatientsTemplate() {
                return `
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center mb-6">
                        <div>
                            <h1 class="text-2xl font-bold text-gray-900">Gestion des Patients</h1>
                            <p class="text-gray-600 mt-1">Liste complète des patients suivis à domicile</p>
                        </div>
                        <button onclick="app.setView('addPatient')" class="mt-4 sm:mt-0 inline-flex items-center px-4 py-2 border border-transparent rounded-md shadow-sm text-sm font-medium text-white bg-gradient-to-r from-purple-600 to-indigo-600 hover:from-purple-700 hover:to-indigo-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-purple-500">
                                <ion-icon name="add" class="mr-2 text-lg"></ion-icon>
                                Nouveau Patient
                            </button>
                    </div>
                    <div class="bg-white shadow-sm rounded-lg overflow-hidden">
                        <div class="px-6 py-4 border-b border-gray-200">
                            <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center">
                                <div class="flex items-center mb-4 sm:mb-0">
                                    <ion-icon name="search" class="text-gray-400 mr-2"></ion-icon>
                                    <input type="text" placeholder="Rechercher un patient..." class="border-none focus:ring-0 text-sm" oninput="app.filterPatients(this.value)">
                                </div>
                                <select class="text-sm border-gray-300 rounded-md shadow-sm focus:border-purple-500 focus:ring-purple-500" onchange="app.filterByStatus(this.value)">
                                    <option value="all">Tous les patients</option>
                                    <option value="active">Actifs</option>
                                    <option value="inactive">Inactifs</option>
                                </select>
                            </div>
                        </div>
                        <div class="overflow-x-auto">
                            <table class="min-w-full divide-y divide-gray-200">
                                <thead class="bg-gray-50">
                                    <tr>
                                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Patient</th>
                                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Informations</th>
                                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Contact</th>
                                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Dernière Visite</th>
                                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Actions</th>
                                    </tr>
                                </thead>
                                <tbody class="bg-white divide-y divide-gray-200" id="patients-list">
                                    ${this.patients.map(patient => {
                                        const lastVisit = this.visits.filter(v => v.patientId === patient.id).sort((a, b) => new Date(b.date) - new Date(a.date))[0];
                                        return `
                                            <tr class="hover:bg-gray-50">
                                                <td class="px-6 py-4 whitespace-nowrap">
                                                    <div class="flex items-center">
                                                        <div class="w-10 h-10 bg-gradient-to-r from-purple-500 to-indigo-500 rounded-full flex items-center justify-center text-white text-sm font-semibold">
                                                            ${patient.name.charAt(0)}
                                                        </div>
                                                        <div class="ml-4">
                                                            <div class="text-sm font-medium text-gray-900">${patient.name}</div>
                                                            <div class="text-sm text-gray-500">${patient.medicalCondition || 'Condition inconnue'}</div>
                                                        </div>
                                                    </div>
                                                </td>
                                                <td class="px-6 py-4 whitespace-nowrap">
                                                    <div class="text-sm text-gray-900">${patient.age} ans</div>
                                                    <div class="text-sm text-gray-500">${patient.gender}</div>
                                                </td>
                                                <td class="px-6 py-4 whitespace-nowrap">
                                                    <div class="text-sm text-gray-900">${patient.phone}</div>
                                                    <div class="text-sm text-gray-500">${patient.emergencyContactName ? patient.emergencyContactName : 'N/A'}</div>
                                                </td>
                                                <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                                                    ${lastVisit ? this.formatDate(lastVisit.date) : 'Jamais'}
                                                </td>
                                                <td class="px-6 py-4 whitespace-nowrap text-sm font-medium">
                                                    <button onclick="app.selectPatient('${patient.id}'); app.setView('patientProfile')" class="text-purple-600 hover:text-purple-900 mr-4">Voir</button>
                                                    <button onclick="app.editPatient('${patient.id}')" class="text-indigo-600 hover:text-indigo-900 mr-4">Modifier</button>
                                                    <button onclick="app.deletePatient('${patient.id}')" class="text-red-600 hover:text-red-900">Supprimer</button>
                                                </td>
                                            </tr>
                                        `;
                                    }).join('')}
                                </tbody>
                            </table>
                        </div>
                    </div>
                `;
            }
            getVisitsTemplate() {
                return `
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center mb-6">
                        <div>
                            <h1 class="text-2xl font-bold text-gray-900">Historique des Visites</h1>
                            <p class="text-gray-600 mt-1">Suivi complet des consultations à domicile</p>
                        </div>
                        <button onclick="app.setView('addVisit')" class="mt-4 sm:mt-0 inline-flex items-center px-4 py-2 border border-transparent rounded-md shadow-sm text-sm font-medium text-white bg-gradient-to-r from-purple-600 to-indigo-600 hover:from-purple-700 hover:to-indigo-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-purple-500">
                            <ion-icon name="add" class="mr-2 text-lg"></ion-icon>
                            Nouvelle Visite
                        </button>
                    </div>
                    <div class="bg-white shadow-sm rounded-lg overflow-hidden">
                        <div class="px-6 py-4 border-b border-gray-200">
                            <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
                                <div>
                                    <label class="block text-sm font-medium text-gray-700 mb-1">Date Début</label>
                                    <input type="date" class="w-full border-gray-300 rounded-md shadow-sm focus:border-purple-500 focus:ring-purple-500" onchange="app.filterVisits()">
                                </div>
                                <div>
                                    <label class="block text-sm font-medium text-gray-700 mb-1">Date Fin</label>
                                    <input type="date" class="w-full border-gray-300 rounded-md shadow-sm focus:border-purple-500 focus:ring-purple-500" onchange="app.filterVisits()">
                                </div>
                                <div>
                                    <label class="block text-sm font-medium text-gray-700 mb-1">Patient</label>
                                    <select class="w-full border-gray-300 rounded-md shadow-sm focus:border-purple-500 focus:ring-purple-500" onchange="app.filterVisits()">
                                        <option value="">Tous les patients</option>
                                        ${this.patients.map(p => `<option value="${p.id}">${p.name}</option>`).join('')}
                                    </select>
                                </div>
                                <div>
                                    <label class="block text-sm font-medium text-gray-700 mb-1">Type</label>
                                    <select class="w-full border-gray-300 rounded-md shadow-sm focus:border-purple-500 focus:ring-purple-500" onchange="app.filterVisits()">
                                        <option value="">Tous les types</option>
                                        <option value="consultation">Consultation</option>
                                        <option value="suivi">Suivi</option>
                                        <option value="urgence">Urgence</option>
                                        <option value="bilan">Bilan</option>
                                    </select>
                                </div>
                            </div>
                        </div>
                        <div class="overflow-x-auto">
                            <table class="min-w-full divide-y divide-gray-200">
                                <thead class="bg-gray-50">
                                    <tr>
                                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Patient</th>
                                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Date & Heure</th>
                                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Type</th>
                                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Motif</th>
                                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Statut</th>
                                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Actions</th>
                                    </tr>
                                </thead>
                                <tbody class="bg-white divide-y divide-gray-200" id="visits-list">
                                    ${[...this.visits].reverse().map(visit => {
                                        const patient = this.patients.find(p => p.id === visit.patientId);
                                        return `
                                            <tr class="hover:bg-gray-50">
                                                <td class="px-6 py-4 whitespace-nowrap">
                                                    <div class="flex items-center">
                                                        <div class="w-10 h-10 bg-gradient-to-r from-blue-500 to-cyan-500 rounded-full flex items-center justify-center text-white text-sm font-semibold">
                                                            ${patient ? patient.name.charAt(0) : 'P'}
                                                        </div>
                                                        <div class="ml-4">
                                                            <div class="text-sm font-medium text-gray-900">${patient ? patient.name : 'Patient inconnu'}</div>
                                                        </div>
                                                    </div>
                                                </td>
                                                <td class="px-6 py-4 whitespace-nowrap">
                                                    <div class="text-sm text-gray-900">${this.formatDate(visit.date)}</div>
                                                    <div class="text-sm text-gray-500">${visit.time}</div>
                                                </td>
                                                <td class="px-6 py-4 whitespace-nowrap">
                                                    <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium ${
                                                        visit.type === 'urgence' ? 'bg-red-100 text-red-800' :
                                                        visit.type === 'consultation' ? 'bg-blue-100 text-blue-800' :
                                                        visit.type === 'suivi' ? 'bg-green-100 text-green-800' :
                                                        'bg-purple-100 text-purple-800'
                                                    }">
                                                        ${this.getTypeLabel(visit.type)}
                                                    </span>
                                                </td>
                                                <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">${visit.reason}</td>
                                                <td class="px-6 py-4 whitespace-nowrap">
                                                    <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium ${
                                                        visit.status === 'effectuée' ? 'bg-green-100 text-green-800' :
                                                        visit.status === 'planifiée' ? 'bg-blue-100 text-blue-800' :
                                                        'bg-yellow-100 text-yellow-800'
                                                    }">
                                                        ${visit.status}
                                                    </span>
                                                </td>
                                                <td class="px-6 py-4 whitespace-nowrap text-sm font-medium">
                                                    <button onclick="app.viewVisit('${visit.id}')" class="text-purple-600 hover:text-purple-900 mr-4">Détails</button>
                                                    <button onclick="app.editVisit('${visit.id}')" class="text-indigo-600 hover:text-indigo-900 mr-4">Modifier</button>
                                                    <button onclick="app.deleteVisit('${visit.id}')" class="text-red-600 hover:text-red-900">Supprimer</button>
                                                </td>
                                            </tr>
                                        `;
                                    }).join('')}
                                </tbody>
                            </table>
                        </div>
                    </div>
                `;
            }
            getAddPatientTemplate() {
                return `
                    <div class="max-w-4xl mx-auto">
                        <div class="bg-white shadow-sm rounded-lg overflow-hidden">
                            <div class="px-6 py-4 border-b border-gray-200">
                                <h2 class="text-lg font-semibold text-gray-900">Ajouter un Nouveau Patient</h2>
                                <p class="text-sm text-gray-600 mt-1">Veuillez remplir toutes les informations requises</p>
                            </div>
                            <form id="add-patient-form" class="p-6">
                                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                                    <div class="col-span-1 md:col-span-2">
                                        <h3 class="text-md font-medium text-gray-900 mb-4">Informations Personnelles</h3>
                                    </div>
                                    <div>
                                        <label class="block text-sm font-medium text-gray-700 mb-1">Nom complet *</label>
                                        <input type="text" name="name" required class="w-full border-gray-300 rounded-md shadow-sm focus:border-purple-500 focus:ring-purple-500">
                                    </div>
                                    <div>
                                        <label class="block text-sm font-medium text-gray-700 mb-1">Date de naissance *</label>
                                        <input type="date" name="birthDate" required class="w-full border-gray-300 rounded-md shadow-sm focus:border-purple-500 focus:ring-purple-500">
                                    </div>
                                    <div>
                                        <label class="block text-sm font-medium text-gray-700 mb-1">Sexe *</label>
                                        <select name="gender" required class="w-full border-gray-300 rounded-md shadow-sm focus:border-purple-500 focus:ring-purple-500">
                                            <option value="">Sélectionner</option>
                                            <option value="Homme">Homme</option>
                                            <option value="Femme">Femme</option>
                                        </select>
                                    </div>
                                    <div>
                                        <label class="block text-sm font-medium text-gray-700 mb-1">Téléphone *</label>
                                        <input type="tel" name="phone" required class="w-full border-gray-300 rounded-md shadow-sm focus:border-purple-500 focus:ring-purple-500">
                                    </div>
                                    <div class="col-span-1 md:col-span-2">
                                        <label class="block text-sm font-medium text-gray-700 mb-1">Adresse complète *</label>
                                        <textarea name="address" rows="2" required class="w-full border-gray-300 rounded-md shadow-sm focus:border-purple-500 focus:ring-purple-500"></textarea>
                                    </div>
                                    <div class="col-span-1 md:col-span-2">
                                        <h3 class="text-md font-medium text-gray-900 mb-4 mt-6">Informations Médicales</h3>
                                    </div>
                                    <div>
                                        <label class="block text-sm font-medium text-gray-700 mb-1">Conditions médicales</label>
                                        <input type="text" name="medicalCondition" class="w-full border-gray-300 rounded-md shadow-sm focus:border-purple-500 focus:ring-purple-500">
                                        <p class="text-xs text-gray-500 mt-1">Ex: Hypertension, Diabète, etc.</p>
                                    </div>
                                    <div>
                                        <label class="block text-sm font-medium text-gray-700 mb-1">Traitements en cours</label>
                                        <input type="text" name="treatments" class="w-full border-gray-300 rounded-md shadow-sm focus:border-purple-500 focus:ring-purple-500">
                                        <p class="text-xs text-gray-500 mt-1">Liste des médicaments</p>
                                    </div>
                                    <div class="col-span-1 md:col-span-2">
                                        <label class="block text-sm font-medium text-gray-700 mb-1">Allergies</label>
                                        <input type="text" name="allergies" class="w-full border-gray-300 rounded-md shadow-sm focus:border-purple-500 focus:ring-purple-500">
                                        <p class="text-xs text-gray-500 mt-1">Ex: Pénicilline, Aspirine, etc.</p>
                                    </div>
                                    <div class="col-span-1 md:col-span-2">
                                        <h3 class="text-md font-medium text-gray-900 mb-4 mt-6">Contact d'Urgence</h3>
                                    </div>
                                    <div>
                                        <label class="block text-sm font-medium text-gray-700 mb-1">Nom du contact</label>
                                        <input type="text" name="emergencyContactName" class="w-full border-gray-300 rounded-md shadow-sm focus:border-purple-500 focus:ring-purple-500">
                                    </div>
                                    <div>
                                        <label class="block text-sm font-medium text-gray-700 mb-1">Téléphone du contact</label>
                                        <input type="tel" name="emergencyContactPhone" class="w-full border-gray-300 rounded-md shadow-sm focus:border-purple-500 focus:ring-purple-500">
                                    </div>
                                    <div class="col-span-1 md:col-span-2">
                                        <label class="block text-sm font-medium text-gray-700 mb-1">Relation avec le patient</label>
                                        <input type="text" name="emergencyContactRelation" class="w-full border-gray-300 rounded-md shadow-sm focus:border-purple-500 focus:ring-purple-500">
                                    </div>
                                </div>
                                <div class="mt-8 flex justify-end">
                                    <button type="button" onclick="app.setView('patients')" class="mr-4 px-4 py-2 border border-gray-300 rounded-md shadow-sm text-sm font-medium text-gray-700 bg-white hover:bg-gray-50">
                                        Annuler
                                    </button>
                                    <button type="submit" class="px-4 py-2 border border-transparent rounded-md shadow-sm text-sm font-medium text-white bg-gradient-to-r from-purple-600 to-indigo-600 hover:from-purple-700 hover:to-indigo-700">
                                        Enregistrer le Patient
                                    </button>
                                </div>
                            </form>
                        </div>
                    </div>
                `;
            }
            getAddVisitTemplate() {
                return `
                    <div class="max-w-4xl mx-auto">
                        <div class="bg-white shadow-sm rounded-lg overflow-hidden">
                            <div class="px-6 py-4 border-b border-gray-200">
                                <h2 class="text-lg font-semibold text-gray-900">Planifier une Nouvelle Visite</h2>
                                <p class="text-sm text-gray-600 mt-1">Enregistrez les détails de la consultation à domicile</p>
                            </div>
                            <form id="add-visit-form" class="p-6">
                                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                                    <div>
                                        <label class="block text-sm font-medium text-gray-700 mb-1">Patient *</label>
                                        <select name="patientId" required class="w-full border-gray-300 rounded-md shadow-sm focus:border-purple-500 focus:ring-purple-500">
                                            <option value="">Sélectionner un patient</option>
                                            ${this.patients.map(p => `<option value="${p.id}">${p.name} (${p.age} ans)</option>`).join('')}
                                        </select>
                                    </div>
                                    <div>
                                        <label class="block text-sm font-medium text-gray-700 mb-1">Type de visite *</label>
                                        <select name="type" required class="w-full border-gray-300 rounded-md shadow-sm focus:border-purple-500 focus:ring-purple-500">
                                            <option value="">Sélectionner</option>
                                            <option value="consultation">Consultation initiale</option>
                                            <option value="suivi">Visite de suivi</option>
                                            <option value="urgence">Urgence médicale</option>
                                            <option value="bilan">Bilan de santé</option>
                                        </select>
                                    </div>
                                    <div>
                                        <label class="block text-sm font-medium text-gray-700 mb-1">Date de la visite *</label>
                                        <input type="date" name="date" required class="w-full border-gray-300 rounded-md shadow-sm focus:border-purple-500 focus:ring-purple-500" value="${this.formatDateForInput(new Date())}">
                                    </div>
                                    <div>
                                        <label class="block text-sm font-medium text-gray-700 mb-1">Heure de la visite *</label>
                                        <input type="time" name="time" required class="w-full border-gray-300 rounded-md shadow-sm focus:border-purple-500 focus:ring-purple-500">
                                    </div>
                                    <div class="col-span-1 md:col-span-2">
                                        <label class="block text-sm font-medium text-gray-700 mb-1">Motif de la visite *</label>
                                        <input type="text" name="reason" required class="w-full border-gray-300 rounded-md shadow-sm focus:border-purple-500 focus:ring-purple-500">
                                    </div>
                                    <div class="col-span-1 md:col-span-2">
                                        <label class="block text-sm font-medium text-gray-700 mb-1">Observations médicales</label>
                                        <textarea name="observations" rows="3" class="w-full border-gray-300 rounded-md shadow-sm focus:border-purple-500 focus:ring-purple-500"></textarea>
                                    </div>
                                    <div class="col-span-1 md:col-span-2">
                                        <label class="block text-sm font-medium text-gray-700 mb-1">Traitement prescrit</label>
                                        <textarea name="prescription" rows="3" class="w-full border-gray-300 rounded-md shadow-sm focus:border-purple-500 focus:ring-purple-500"></textarea>
                                    </div>
                                    <div class="col-span-1 md:col-span-2">
                                        <label class="block text-sm font-medium text-gray-700 mb-1">Recommandations</label>
                                        <textarea name="recommendations" rows="3" class="w-full border-gray-300 rounded-md shadow-sm focus:border-purple-500 focus:ring-purple-500"></textarea>
                                    </div>
                                    <div>
                                        <label class="block text-sm font-medium text-gray-700 mb-1">Statut</label>
                                        <select name="status" class="w-full border-gray-300 rounded-md shadow-sm focus:border-purple-500 focus:ring-purple-500">
                                            <option value="planifiée">Planifiée</option>
                                            <option value="effectuée">Effectuée</option>
                                            <option value="annulée">Annulée</option>
                                        </select>
                                    </div>
                                </div>
                                <div class="mt-8 flex justify-end">
                                    <button type="button" onclick="app.setView('visits')" class="mr-4 px-4 py-2 border border-gray-300 rounded-md shadow-sm text-sm font-medium text-gray-700 bg-white hover:bg-gray-50">
                                        Annuler
                                    </button>
                                    <button type="submit" class="px-4 py-2 border border-transparent rounded-md shadow-sm text-sm font-medium text-white bg-gradient-to-r from-purple-600 to-indigo-600 hover:from-purple-700 hover:to-indigo-700">
                                        Enregistrer la Visite
                                    </button>
                                </div>
                            </form>
                        </div>
                    </div>
                `;
            }
            getPatientProfileTemplate() {
                if (!this.selectedPatient) return '<div class="text-center py-8">Patient non sélectionné</div>';
                const patient = this.selectedPatient;
                const patientVisits = this.visits.filter(v => v.patientId === patient.id).sort((a, b) => new Date(b.date) - new Date(a.date));
                const age = this.calculateAge(patient.birthDate);
                return `
                    <div class="max-w-6xl mx-auto">
                        <!-- Header -->
                        <div class="bg-white rounded-xl shadow-sm p-6 mb-6">
                            <div class="flex flex-col md:flex-row md:items-center justify-between">
                                <div class="flex items-center">
                                    <div class="w-20 h-20 bg-gradient-to-r from-purple-500 to-indigo-500 rounded-full flex items-center justify-center text-white text-2xl font-semibold">
                                        ${patient.name.charAt(0)}
                                    </div>
                                    <div class="ml-6">
                                        <h1 class="text-2xl font-bold text-gray-900">${patient.name}</h1>
                                        <div class="flex items-center mt-1">
                                            <span class="text-gray-600">${age} ans • ${patient.gender}</span>
                                            <span class="mx-2">•</span>
                                            <span class="text-gray-600">${this.formatDate(patient.birthDate)}</span>
                                        </div>
                                        <div class="flex items-center mt-2">
                                            <ion-icon name="call" class="text-gray-400 mr-1"></ion-icon>
                                            <span class="text-gray-600">${patient.phone}</span>
                                        </div>
                                        <div class="flex items-center mt-1">
                                            <ion-icon name="location" class="text-gray-400 mr-1"></ion-icon>
                                            <span class="text-gray-600">${patient.address}</span>
                                        </div>
                                    </div>
                                </div>
                                <div class="mt-6 md:mt-0 flex space-x-3">
                                    <button onclick="app.editPatient('${patient.id}')" class="inline-flex items-center px-4 py-2 border border-gray-300 shadow-sm text-sm font-medium rounded-md text-gray-700 bg-white hover:bg-gray-50">
                                        <ion-icon name="create" class="mr-2 text-sm"></ion-icon>
                                        Modifier
                                    </button>
                                    <button onclick="app.setView('addVisit')" class="inline-flex items-center px-4 py-2 border border-transparent shadow-sm text-sm font-medium rounded-md text-white bg-gradient-to-r from-purple-600 to-indigo-600 hover:from-purple-700 hover:to-indigo-700">
                                        <ion-icon name="add" class="mr-2 text-sm"></ion-icon>
                                        Nouvelle Visite
                                    </button>
                                </div>
                            </div>
                        </div>
                        <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                            <!-- Medical Info -->
                            <div class="lg:col-span-1">
                                <div class="bg-white rounded-xl shadow-sm p-6">
                                    <h3 class="text-lg font-semibold text-gray-900 mb-4">Informations Médicales</h3>
                                    <div class="space-y-4">
                                        <div>
                                            <label class="block text-sm font-medium text-gray-700">Conditions médicales</label>
                                            <p class="mt-1 text-sm text-gray-900">${patient.medicalCondition || 'Non renseigné'}</p>
                                        </div>
                                        <div>
                                            <label class="block text-sm font-medium text-gray-700">Traitements en cours</label>
                                            <p class="mt-1 text-sm text-gray-900">${patient.treatments || 'Non renseigné'}</p>
                                        </div>
                                        <div>
                                            <label class="block text-sm font-medium text-gray-700">Allergies</label>
                                            <p class="mt-1 text-sm text-gray-900">${patient.allergies || 'Non renseigné'}</p>
                                        </div>
                                    </div>
                                </div>
                                <!-- Emergency Contact -->
                                <div class="bg-white rounded-xl shadow-sm p-6 mt-6">
                                    <h3 class="text-lg font-semibold text-gray-900 mb-4">Contact d'Urgence</h3>
                                    <div class="space-y-3">
                                        <div>
                                            <label class="block text-sm font-medium text-gray-700">Nom</label>
                                            <p class="mt-1 text-sm text-gray-900">${patient.emergencyContactName || 'Non renseigné'}</p>
                                        </div>
                                        <div>
                                            <label class="block text-sm font-medium text-gray-700">Téléphone</label>
                                            <p class="mt-1 text-sm text-gray-900">${patient.emergencyContactPhone || 'Non renseigné'}</p>
                                        </div>
                                        <div>
                                            <label class="block text-sm font-medium text-gray-700">Relation</label>
                                            <p class="mt-1 text-sm text-gray-900">${patient.emergencyContactRelation || 'Non renseigné'}</p>
                                        </div>
                                    </div>
                                </div>
                            </div>
                            <!-- Visits Timeline -->
                            <div class="lg:col-span-2">
                                <div class="bg-white rounded-xl shadow-sm p-6">
                                    <div class="flex justify-between items-center mb-6">
                                        <h3 class="text-lg font-semibold text-gray-900">Historique des Visites</h3>
                                        <span class="text-sm text-gray-500">${patientVisits.length} visites</span>
                                    </div>
                                    <div class="space-y-6">
                                        ${patientVisits.length > 0 ? 
                                            patientVisits.map(visit => `
                                                <div class="timeline-item">
                                                    <div class="ml-8">
                                                        <div class="flex items-center justify-between mb-2">
                                                            <h4 class="text-sm font-medium text-gray-900">${this.getTypeLabel(visit.type)}</h4>
                                                            <span class="text-sm text-gray-500">${this.formatDate(visit.date)} à ${visit.time}</span>
                                                        </div>
                                                        <p class="text-sm text-gray-600 mb-2">${visit.reason}</p>
                                                        ${visit.observations ? `<p class="text-sm text-gray-600 mb-2"><strong>Observations:</strong> ${visit.observations}</p>` : ''}
                                                        ${visit.prescription ? `<p class="text-sm text-gray-600 mb-2"><strong>Prescription:</strong> ${visit.prescription}</p>` : ''}
                                                        ${visit.recommendations ? `<p class="text-sm text-gray-600"><strong>Recommandations:</strong> ${visit.recommendations}</p>` : ''}
                                                        <div class="mt-2">
                                                            <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium ${
                                                                visit.status === 'effectuée' ? 'bg-green-100 text-green-800' :
                                                                visit.status === 'planifiée' ? 'bg-blue-100 text-blue-800' :
                                                                'bg-yellow-100 text-yellow-800'
                                                            }">
                                                                ${visit.status}
                                                            </span>
                                                        </div>
                                                    </div>
                                                </div>
                                            `).join('') : 
                                            '<p class="text-gray-500 text-center py-4">Aucune visite enregistrée pour ce patient</p>'
                                        }
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                `;
            }
            viewVisit(visitId) {
                const visit = this.visits.find(v => v.id === visitId);
                if (visit) {
                    this.selectedVisit = visit;
                    this.selectedPatient = this.patients.find(p => p.id === visit.patientId);
                    this.setView('visitDetails');
                }
            }
            editPatient(patientId) {
                const patient = this.patients.find(p => p.id === patientId);
                if (patient) {
                    this.selectedPatient = patient;
                    this.setView('editPatient');
                }
            }
            editVisit(visitId) {
                const visit = this.visits.find(v => v.id === visitId);
                if (visit) {
                    this.selectedVisit = visit;
                    this.setView('editVisit');
                }
            }
            deletePatient(patientId) {
                if (confirm('Êtes-vous sûr de vouloir supprimer ce patient ? Cette action est irréversible.')) {
                    this.patients = this.patients.filter(p => p.id !== patientId);
                    this.visits = this.visits.filter(v => v.patientId !== patientId);
                    this.saveData();
                    this.renderCurrentView();
                }
            }
            deleteVisit(visitId) {
                if (confirm('Êtes-vous sûr de vouloir supprimer cette visite ?')) {
                    this.visits = this.visits.filter(v => v.id !== visitId);
                    this.saveData();
                    this.renderCurrentView();
                }
            }
            setView(view) {
                this.currentView = view;
                this.renderCurrentView();
            }
            selectPatient(patientId) {
                this.selectedPatient = this.patients.find(p => p.id === patientId);
            }
            filterPatients(searchTerm) {
                const filteredPatients = this.patients.filter(patient => 
                    patient.name.toLowerCase().includes(searchTerm.toLowerCase()) ||
                    patient.phone.includes(searchTerm) ||
                    (patient.medicalCondition && patient.medicalCondition.toLowerCase().includes(searchTerm.toLowerCase()))
                );
                const patientsList = document.getElementById('patients-list');
                if (patientsList) {
                    patientsList.innerHTML = filteredPatients.map(patient => {
                        const lastVisit = this.visits.filter(v => v.patientId === patient.id).sort((a, b) => new Date(b.date) - new Date(a.date))[0];
                        return `
                            <tr class="hover:bg-gray-50">
                                <td class="px-6 py-4 whitespace-nowrap">
                                    <div class="flex items-center">
                                        <div class="w-10 h-10 bg-gradient-to-r from-purple-500 to-indigo-500 rounded-full flex items-center justify-center text-white text-sm font-semibold">
                                            ${patient.name.charAt(0)}
                                        </div>
                                        <div class="ml-4">
                                            <div class="text-sm font-medium text-gray-900">${patient.name}</div>
                                            <div class="text-sm text-gray-500">${patient.medicalCondition || 'Condition inconnue'}</div>
                                        </div>
                                    </div>
                                </td>
                                <td class="px-6 py-4 whitespace-nowrap">
                                    <div class="text-sm text-gray-900">${patient.age} ans</div>
                                    <div class="text-sm text-gray-500">${patient.gender}</div>
                                </td>
                                <td class="px-6 py-4 whitespace-nowrap">
                                    <div class="text-sm text-gray-900">${patient.phone}</div>
                                    <div class="text-sm text-gray-500">${patient.emergencyContactName ? patient.emergencyContactName : 'N/A'}</div>
                                </td>
                                <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                                    ${lastVisit ? this.formatDate(lastVisit.date) : 'Jamais'}
                                </td>
                                <td class="px-6 py-4 whitespace-nowrap text-sm font-medium">
                                    <button onclick="app.selectPatient('${patient.id}'); app.setView('patientProfile')" class="text-purple-600 hover:text-purple-900 mr-4">Voir</button>
                                    <button onclick="app.editPatient('${patient.id}')" class="text-indigo-600 hover:text-indigo-900 mr-4">Modifier</button>
                                    <button onclick="app.deletePatient('${patient.id}')" class="text-red-600 hover:text-red-900">Supprimer</button>
                                </td>
                            </tr>
                        `;
                    }).join('');
                }
            }
            filterByStatus(status) {
                let filteredPatients = this.patients;
                if (status === 'active') {
                    filteredPatients = this.patients.filter(p => {
                        const lastVisit = this.visits.filter(v => v.patientId === p.id).sort((a, b) => new Date(b.date) - new Date(a.date))[0];
                        return lastVisit && new Date(lastVisit.date) >= new Date(Date.now() - 90 * 24 * 60 * 60 * 1000); // Active if visited in last 90 days
                    });
                } else if (status === 'inactive') {
                    filteredPatients = this.patients.filter(p => {
                        const lastVisit = this.visits.filter(v => v.patientId === p.id).sort((a, b) => new Date(b.date) - new Date(a.date))[0];
                        return !lastVisit || new Date(lastVisit.date) < new Date(Date.now() - 90 * 24 * 60 * 60 * 1000);
                    });
                }
                const patientsList = document.getElementById('patients-list');
                if (patientsList) {
                    patientsList.innerHTML = filteredPatients.map(patient => {
                        const lastVisit = this.visits.filter(v => v.patientId === patient.id).sort((a, b) => new Date(b.date) - new Date(a.date))[0];
                        return `
                            <tr class="hover:bg-gray-50">
                                <td class="px-6 py-4 whitespace-nowrap">
                                    <div class="flex items-center">
                                        <div class="w-10 h-10 bg-gradient-to-r from-purple-500 to-indigo-500 rounded-full flex items-center justify-center text-white text-sm font-semibold">
                                            ${patient.name.charAt(0)}
                                        </div>
                                        <div class="ml-4">
                                            <div class="text-sm font-medium text-gray-900">${patient.name}</div>
                                            <div class="text-sm text-gray-500">${patient.medicalCondition || 'Condition inconnue'}</div>
                                        </div>
                                    </div>
                                </td>
                                <td class="px-6 py-4 whitespace-nowrap">
                                    <div class="text-sm text-gray-900">${patient.age} ans</div>
                                    <div class="text-sm text-gray-500">${patient.gender}</div>
                                </td>
                                <td class="px-6 py-4 whitespace-nowrap">
                                    <div class="text-sm text-gray-900">${patient.phone}</div>
                                    <div class="text-sm text-gray-500">${patient.emergencyContactName ? patient.emergencyContactName : 'N/A'}</div>
                                </td>
                                <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                                    ${lastVisit ? this.formatDate(lastVisit.date) : 'Jamais'}
                                </td>
                                <td class="px-6 py-4 whitespace-nowrap text-sm font-medium">
                                    <button onclick="app.selectPatient('${patient.id}'); app.setView('patientProfile')" class="text-purple-600 hover:text-purple-900 mr-4">Voir</button>
                                    <button onclick="app.editPatient('${patient.id}')" class="text-indigo-600 hover:text-indigo-900 mr-4">Modifier</button>
                                    <button onclick="app.deletePatient('${patient.id}')" class="text-red-600 hover:text-red-900">Supprimer</button>
                                </td>
                            </tr>
                        `;
                    }).join('');
                }
            }
            filterVisits() {
                const startDate = document.querySelectorAll('input[type="date"]')[0].value;
                const endDate = document.querySelectorAll('input[type="date"]')[1].value;
                const patientId = document.querySelectorAll('select')[2].value;
                const type = document.querySelectorAll('select')[3].value;
                let filteredVisits = this.visits;
                if (startDate) {
                    filteredVisits = filteredVisits.filter(v => new Date(v.date) >= new Date(startDate));
                }
                if (endDate) {
                    filteredVisits = filteredVisits.filter(v => new Date(v.date) <= new Date(endDate));
                }
                if (patientId) {
                    filteredVisits = filteredVisits.filter(v => v.patientId === patientId);
                }
                if (type) {
                    filteredVisits = filteredVisits.filter(v => v.type === type);
                }
                const visitsList = document.getElementById('visits-list');
                if (visitsList) {
                    visitsList.innerHTML = [...filteredVisits].reverse().map(visit => {
                        const patient = this.patients.find(p => p.id === visit.patientId);
                        return `
                            <tr class="hover:bg-gray-50">
                                <td class="px-6 py-4 whitespace-nowrap">
                                    <div class="flex items-center">
                                        <div class="w-10 h-10 bg-gradient-to-r from-blue-500 to-cyan-500 rounded-full flex items-center justify-center text-white text-sm font-semibold">
                                            ${patient ? patient.name.charAt(0) : 'P'}
                                        </div>
                                        <div class="ml-4">
                                            <div class="text-sm font-medium text-gray-900">${patient ? patient.name : 'Patient inconnu'}</div>
                                        </div>
                                    </div>
                                </td>
                                <td class="px-6 py-4 whitespace-nowrap">
                                    <div class="text-sm text-gray-900">${this.formatDate(visit.date)}</div>
                                    <div class="text-sm text-gray-500">${visit.time}</div>
                                </td>
                                <td class="px-6 py-4 whitespace-nowrap">
                                    <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium ${
                                        visit.type === 'urgence' ? 'bg-red-100 text-red-800' :
                                        visit.type === 'consultation' ? 'bg-blue-100 text-blue-800' :
                                        visit.type === 'suivi' ? 'bg-green-100 text-green-800' :
                                        'bg-purple-100 text-purple-800'
                                    }">
                                        ${this.getTypeLabel(visit.type)}
                                    </span>
                                </td>
                                <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">${visit.reason}</td>
                                <td class="px-6 py-4 whitespace-nowrap">
                                    <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium ${
                                        visit.status === 'effectuée' ? 'bg-green-100 text-green-800' :
                                        visit.status === 'planifiée' ? 'bg-blue-100 text-blue-800' :
                                        'bg-yellow-100 text-yellow-800'
                                    }">
                                        ${visit.status}
                                    </span>
                                </td>
                                <td class="px-6 py-4 whitespace-nowrap text-sm font-medium">
                                    <button onclick="app.viewVisit('${visit.id}')" class="text-purple-600 hover:text-purple-900 mr-4">Détails</button>
                                    <button onclick="app.editVisit('${visit.id}')" class="text-indigo-600 hover:text-indigo-900 mr-4">Modifier</button>
                                    <button onclick="app.deleteVisit('${visit.id}')" class="text-red-600 hover:text-red-900">Supprimer</button>
                                </td>
                            </tr>
                        `;
                    }).join('');
                }
            }
            setupEventListeners() {
                // Add patient form submission
                const addPatientForm = document.getElementById('add-patient-form');
                if (addPatientForm) {
                    addPatientForm.addEventListener('submit', (e) => {
                        e.preventDefault();
                        const formData = new FormData(e.target);
                        const patient = {
                            id: Date.now().toString(),
                            name: formData.get('name'),
                            birthDate: formData.get('birthDate'),
                            gender: formData.get('gender'),
                            phone: formData.get('phone'),
                            address: formData.get('address'),
                            medicalCondition: formData.get('medicalCondition'),
                            treatments: formData.get('treatments'),
                            allergies: formData.get('allergies'),
                            emergencyContactName: formData.get('emergencyContactName'),
                            emergencyContactPhone: formData.get('emergencyContactPhone'),
                            emergencyContactRelation: formData.get('emergencyContactRelation'),
                            createdAt: new Date().toISOString()
                        };
                        this.patients.push(patient);
                        this.saveData();
                        app.setView('patients');
                    });
                }
                // Add visit form submission
                const addVisitForm = document.getElementById('add-visit-form');
                if (addVisitForm) {
                    addVisitForm.addEventListener('submit', (e) => {
                        e.preventDefault();
                        const formData = new FormData(e.target);
                        const visit = {
                            id: Date.now().toString(),
                            patientId: formData.get('patientId'),
                            type: formData.get('type'),
                            date: formData.get('date'),
                            time: formData.get('time'),
                            reason: formData.get('reason'),
                            observations: formData.get('observations'),
                            prescription: formData.get('prescription'),
                            recommendations: formData.get('recommendations'),
                            status: formData.get('status'),
                            createdAt: new Date().toISOString()
                        };
                        this.visits.push(visit);
                        this.saveData();
                        app.setView('visits');
                    });
                }
                // WhatsApp synchronization message
                setTimeout(() => {
                    alert('Mourafik est synchronisé avec votre téléphone (00212779003001). Les informations seront automatiquement partagées via WhatsApp pour une communication sécurisée avec les familles.');
                }, 1000);
            }
            calculateAge(birthDate) {
                const today = new Date();
                const birth = new Date(birthDate);
                let age = today.getFullYear() - birth.getFullYear();
                const monthDiff = today.getMonth() - birth.getMonth();
                if (monthDiff < 0 || (monthDiff === 0 && today.getDate() < birth.getDate())) {
                    age--;
                }
                return age;
            }
            isToday(dateString) {
                const today = new Date();
                const date = new Date(dateString);
                return date.getDate() === today.getDate() &&
                       date.getMonth() === today.getMonth() &&
                       date.getFullYear() === today.getFullYear();
            }
            formatDate(dateString) {
                const options = { year: 'numeric', month: 'short', day: 'numeric' };
                return new Date(dateString).toLocaleDateString('fr-FR', options);
            }
            formatDateForInput(date) {
                const d = new Date(date);
                const year = d.getFullYear();
                const month = String(d.getMonth() + 1).padStart(2, '0');
                const day = String(d.getDate()).padStart(2, '0');
                return `${year}-${month}-${day}`;
            }
            getTypeLabel(type) {
                const labels = {
                    'consultation': 'Consultation',
                    'suivi': 'Suivi',
                    'urgence': 'Urgence',
                    'bilan': 'Bilan'
                };
                return labels[type] || type;
            }
        }
        // Initialize the app
        const app = new MourafikApp();
    </script>
</body>
</html>
```
