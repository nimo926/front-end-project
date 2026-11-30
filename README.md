// Mobile navigation
const menuToggle = document.getElementById('menuToggle');
const navLinks = document.getElementById('navLinks');
const header = document.getElementById('header');

menuToggle.addEventListener('click', () => {
  const isOpen = navLinks.classList.toggle('open');
  menuToggle.setAttribute('aria-expanded', isOpen);
  menuToggle.setAttribute('aria-label', isOpen ? 'Close navigation' : 'Open navigation');
});

document.querySelectorAll('.nav-links a').forEach(link => {
  link.addEventListener('click', () => {
    navLinks.classList.remove('open');
    menuToggle.setAttribute('aria-expanded', 'false');
  });
});

window.addEventListener('scroll', () => {
  header.classList.toggle('scrolled', window.scrollY > 80);
});

// Hero image slider
const slides = [...document.querySelectorAll('.slide')];
const locations = ['Lake Nakuru National Park', 'Lake Naivasha', 'Menengai Crater'];
let currentSlide = 0;
let sliderTimer;

function showSlide(index) {
  slides.forEach((slide, i) => slide.classList.toggle('active', i === index));
  document.getElementById('currentSlide').textContent = String(index + 1).padStart(2, '0');
  document.getElementById('slideLocation').textContent = locations[index];
  currentSlide = index;
}

function nextSlide() {
  showSlide((currentSlide + 1) % slides.length);
}

function previousSlide() {
  showSlide((currentSlide - 1 + slides.length) % slides.length);
}

function startSlider() {
  clearInterval(sliderTimer);
  sliderTimer = setInterval(nextSlide, 6000);
}

document.getElementById('nextSlide').addEventListener('click', () => { nextSlide(); startSlider(); });
document.getElementById('prevSlide').addEventListener('click', () => { previousSlide(); startSlider(); });
startSlider();

// Attraction filtering
const filterButtons = document.querySelectorAll('.filter');
const cards = document.querySelectorAll('.card');

filterButtons.forEach(button => {
  button.addEventListener('click', () => {
    filterButtons.forEach(item => item.classList.remove('active'));
    button.classList.add('active');
    const filter = button.dataset.filter;

    cards.forEach(card => {
      const categories = card.dataset.category.split(' ');
      card.classList.toggle('hidden', filter !== 'all' && !categories.includes(filter));
    });
  });
});

// Set minimum travel date to today
const dateInput = document.getElementById('date');
const today = new Date().toISOString().split('T')[0];
dateInput.min = today;

// Enquiry form validation
const form = document.getElementById('enquiryForm');
const successMessage = document.getElementById('formSuccess');

function setError(fieldId, message) {
  const field = document.getElementById(fieldId);
  const wrapper = field.closest('.field');
  wrapper.classList.toggle('invalid', Boolean(message));
  wrapper.querySelector('.error').textContent = message;
}

function validateForm() {
  let isValid = true;
  const name = document.getElementById('fullName').value.trim();
  const email = document.getElementById('email').value.trim();
  const phone = document.getElementById('phone').value.trim();
  const visitors = document.getElementById('visitors').value;
  const attraction = document.getElementById('attraction').value;
  const date = dateInput.value;

  if (name.length < 2) { setError('fullName', 'Please enter your full name.'); isValid = false; }
  else setError('fullName', '');

  const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/;
  if (!emailPattern.test(email)) { setError('email', 'Enter a valid email address.'); isValid = false; }
  else setError('email', '');

  const digits = phone.replace(/\D/g, '');
  const phonePattern = /^\+?[0-9 ()-]{7,18}$/;
  if (!phonePattern.test(phone) || digits.length < 7 || digits.length > 15) {
    setError('phone', 'Enter a valid phone number.'); isValid = false;
  } else setError('phone', '');

  if (!visitors || Number(visitors) < 1 || Number(visitors) > 50) {
    setError('visitors', 'Enter between 1 and 50 visitors.'); isValid = false;
  } else setError('visitors', '');

  if (!attraction) { setError('attraction', 'Please choose an attraction.'); isValid = false; }
  else setError('attraction', '');

  if (!date) { setError('date', 'Please choose a travel date.'); isValid = false; }
  else if (date < today) { setError('date', 'Travel date cannot be in the past.'); isValid = false; }
  else setError('date', '');

  return isValid;
}

form.addEventListener('submit', event => {
  event.preventDefault();
  successMessage.classList.remove('show');
  if (validateForm()) {
    successMessage.classList.add('show');
    form.reset();
    successMessage.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
  }
});

// Clear individual errors while users correct fields
form.querySelectorAll('input, select').forEach(input => {
  input.addEventListener('input', () => {
    if (!input.closest('.field').classList.contains('invalid')) return;
    setError(input.id, '');
  });
});

// Highlight navigation links while sections are visible
const observedSections = document.querySelectorAll('main section[id]');
const navItems = document.querySelectorAll('.nav-links a');

const sectionObserver = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if (!entry.isIntersecting) return;
    navItems.forEach(link => link.classList.toggle('active', link.getAttribute('href') === '#' + entry.target.id));
  });
}, { rootMargin: '-45% 0px -45%', threshold: 0 });

observedSections.forEach(section => 
sectionObserver.observe(section));
