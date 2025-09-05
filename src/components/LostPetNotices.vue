<template>
  <v-app>
    <!-- Hero Section -->
    <v-container fluid class="hero-section pa-0">
      <v-row no-gutters>
        <v-col cols="12">
          <div class="hero-gradient pa-8 pa-md-12">
              <v-container>
                <v-row align="center" justify="center">
                  <v-col cols="12" md="8" class="text-center">
                    <h1 class="display-1 font-weight-bold mb-4 text-white">
                      Help Bring Pets Home
                    </h1>
                    <p class="headline mb-6 text-white">
                      Connect with your community to reunite lost pets with their families
                    </p>
                    
                    <!-- Stats -->
                    <v-row class="mb-8">
                      <v-col cols="4">
                        <div class="text-center">
                          <div class="display-1 font-weight-bold text-white">247</div>
                          <div class="body-1 text-white">Pets Found</div>
                        </div>
                      </v-col>
                      <v-col cols="4">
                        <div class="text-center">
                          <div class="display-1 font-weight-bold text-white">89</div>
                          <div class="body-1 text-white">Active Cases</div>
                        </div>
                      </v-col>
                      <v-col cols="4">
                        <div class="text-center">
                          <div class="display-1 font-weight-bold text-white">1.2k</div>
                          <div class="body-1 text-white">Community Members</div>
                        </div>
                      </v-col>
                    </v-row>
  
                    <!-- Quick Search -->
                    <v-card class="mx-auto" max-width="600" elevation="8">
                      <v-card-text class="pa-4">
                        <v-text-field
                          v-model="quickSearch"
                          label="Search for a lost pet..."
                          prepend-inner-icon="mdi-magnify"
                          variant="outlined"
                          hide-details
                          @input="performQuickSearch"
                        ></v-text-field>
                      </v-card-text>
                    </v-card>
  
                    <div class="mt-6">
                      <v-btn
                        color="warning"
                        size="large"
                        class="mr-4 mb-2"
                        @click="showSubmitForm = true"
                      >
                        <v-icon left>mdi-plus</v-icon>
                        Report Lost Pet
                      </v-btn>
                      <v-btn
                        variant="outlined"
                        color="white"
                        size="large"
                        class="mb-2"
                        @click="scrollToListings"
                      >
                        Browse All Pets
                      </v-btn>
                    </div>
                  </v-col>
                </v-row>
              </v-container>
          </div>
        </v-col>
      </v-row>
    </v-container>
  
    <!-- Advanced Search & Filters -->
      <v-container class="py-8">
        <v-card elevation="2" class="mb-6">
          <v-card-title class="d-flex align-center">
            <v-icon class="mr-2">mdi-filter-variant</v-icon>
            Search & Filter Pets
            <v-spacer></v-spacer>
            <v-btn
              variant="text"
              @click="showAdvancedFilters = !showAdvancedFilters"
            >
              {{ showAdvancedFilters ? 'Hide' : 'Show' }} Advanced Filters
              <v-icon>{{ showAdvancedFilters ? 'mdi-chevron-up' : 'mdi-chevron-down' }}</v-icon>
            </v-btn>
          </v-card-title>
          
          <v-card-text>
            <v-row>
              <v-col cols="12" md="6">
                <v-text-field
                  v-model="filters.search"
                  label="Search pets..."
                  prepend-inner-icon="mdi-magnify"
                  variant="outlined"
                  hide-details
                ></v-text-field>
              </v-col>
              <v-col cols="12" md="3">
                <v-select
                  v-model="filters.species"
                  :items="speciesOptions"
                  label="Species"
                  variant="outlined"
                  hide-details
                  clearable
                ></v-select>
              </v-col>
              <v-col cols="12" md="3">
                <v-select
                  v-model="filters.sortBy"
                  :items="sortOptions"
                  label="Sort by"
                  variant="outlined"
                  hide-details
                ></v-select>
              </v-col>
            </v-row>
  
            <v-expand-transition>
              <div v-show="showAdvancedFilters">
                <v-divider class="my-4"></v-divider>
                <v-row>
                  <v-col cols="12" md="4">
                    <v-select
                      v-model="filters.size"
                      :items="sizeOptions"
                      label="Size"
                      variant="outlined"
                      hide-details
                      clearable
                    ></v-select>
                  </v-col>
                  <v-col cols="12" md="4">
                    <v-text-field
                      v-model="filters.location"
                      label="Location"
                      prepend-inner-icon="mdi-map-marker"
                      variant="outlined"
                      hide-details
                    ></v-text-field>
                  </v-col>
                  <v-col cols="12" md="4">
                    <v-select
                      v-model="filters.dateRange"
                      :items="dateRangeOptions"
                      label="Lost within"
                      variant="outlined"
                      hide-details
                      clearable
                    ></v-select>
                  </v-col>
                </v-row>
                <v-row class="mt-2">
                  <v-col cols="12" md="6">
                    <v-checkbox
                      v-model="filters.hasReward"
                      label="Has reward offered"
                      hide-details
                    ></v-checkbox>
                  </v-col>
                  <v-col cols="12" md="6">
                    <v-checkbox
                      v-model="filters.hasMicrochip"
                      label="Has microchip"
                      hide-details
                    ></v-checkbox>
                  </v-col>
                </v-row>
              </div>
            </v-expand-transition>
          </v-card-text>
        </v-card>
  
        <!-- Results Summary -->
        <div class="d-flex align-center mb-4">
          <v-chip color="primary" variant="outlined">
            {{ filteredPets.length }} pets found
          </v-chip>
          <v-spacer></v-spacer>
          <v-btn
            variant="text"
            @click="clearFilters"
            v-if="hasActiveFilters"
          >
            Clear Filters
          </v-btn>
        </div>
      </v-container>
  
    <!-- Pet Listings -->
      <v-container ref="listingsSection">
        <v-row>
          <v-col
            v-for="pet in filteredPets"
            :key="pet.id"
            cols="12"
            sm="6"
            md="4"
            lg="3"
          >
            <v-card
              class="pet-card"
              elevation="2"
              hover
              @click="openPetModal(pet)"
            >
              <v-img
                :src="pet.image"
                height="200"
                cover
              >
                <template v-slot:placeholder>
                  <v-row class="fill-height ma-0" align="center" justify="center">
                    <v-progress-circular indeterminate color="grey lighten-5"></v-progress-circular>
                  </v-row>
                </template>
                
                <div class="pet-card-overlay">
                  <v-chip
                    :color="pet.species === 'Dog' ? 'blue' : pet.species === 'Cat' ? 'purple' : 'green'"
                    size="small"
                    class="ma-2"
                  >
                    {{ pet.species }}
                  </v-chip>
                  <v-chip
                    v-if="pet.reward"
                    color="warning"
                    size="small"
                    class="ma-2"
                  >
                    <v-icon left size="small">mdi-currency-usd</v-icon>
                    Reward
                  </v-chip>
                </div>
              </v-img>
  
              <v-card-title class="pb-2">
                {{ pet.name }}
              </v-card-title>
  
              <v-card-text class="pt-0">
                <div class="text-body-2 mb-2">
                  <v-icon size="small" class="mr-1">mdi-map-marker</v-icon>
                  {{ pet.lastSeenLocation }}
                </div>
                <div class="text-body-2 mb-2">
                  <v-icon size="small" class="mr-1">mdi-calendar</v-icon>
                  Lost {{ formatDate(pet.dateLost) }}
                </div>
                <p class="text-body-2 text-truncate">
                  {{ pet.description }}
                </p>
              </v-card-text>
  
              <v-card-actions>
                <v-btn
                  color="primary"
                  variant="text"
                  size="small"
                  @click.stop="openPetModal(pet)"
                >
                  View Details
                </v-btn>
                <v-spacer></v-spacer>
                <v-btn
                  color="success"
                  variant="text"
                  size="small"
                  @click.stop="contactOwner(pet)"
                >
                  <v-icon left size="small">mdi-phone</v-icon>
                  Contact
                </v-btn>
              </v-card-actions>
            </v-card>
          </v-col>
        </v-row>
  
        <div v-if="filteredPets.length === 0" class="text-center py-8">
          <v-icon size="64" color="grey">mdi-magnify</v-icon>
          <h3 class="text-h5 mt-4 mb-2">No pets found</h3>
          <p class="text-body-1">Try adjusting your search filters or check back later.</p>
        </div>
      </v-container>
  
    <!-- Success Stories Section -->
      <v-container class="py-8 bg-grey-lighten-5">
        <v-row>
          <v-col cols="12">
            <h2 class="text-h4 text-center mb-6">Success Stories</h2>
            <v-row>
              <v-col
                v-for="story in successStories"
                :key="story.id"
                cols="12"
                md="4"
              >
                <v-card elevation="2" class="h-100">
                  <v-img
                    :src="story.image"
                    height="200"
                    cover
                  ></v-img>
                  <v-card-title>{{ story.petName }}</v-card-title>
                  <v-card-text>
                    <p class="text-body-2">{{ story.story }}</p>
                    <div class="text-caption text-grey mt-2">
                      Reunited {{ story.daysToReunite }} days after being lost
                    </div>
                  </v-card-text>
                </v-card>
              </v-col>
            </v-row>
          </v-col>
        </v-row>
      </v-container>
  
    <!-- Pet Detail Modal -->
      <v-dialog
        v-model="showPetModal"
        max-width="800"
        scrollable
      >
        <v-card v-if="selectedPet">
          <v-card-title class="d-flex align-center">
            <div>
              <h2>{{ selectedPet.name }}</h2>
              <div class="text-subtitle-1 text-grey">
                {{ selectedPet.species }} • {{ selectedPet.breed }}
              </div>
            </div>
            <v-spacer></v-spacer>
            <v-btn
              icon
              variant="text"
              @click="showPetModal = false"
            >
              <v-icon>mdi-close</v-icon>
            </v-btn>
          </v-card-title>
  
          <v-card-text class="pa-0">
            <v-img
              :src="selectedPet.image"
              height="300"
              cover
            ></v-img>
  
            <div class="pa-4">
              <v-row>
                <v-col cols="12" md="8">
                  <h3 class="text-h6 mb-3">Pet Information</h3>
                  <v-list density="compact">
                    <v-list-item>
                      <v-list-item-title>Species:</v-list-item-title>
                      <v-list-item-subtitle>{{ selectedPet.species }}</v-list-item-subtitle>
                    </v-list-item>
                    <v-list-item>
                      <v-list-item-title>Breed:</v-list-item-title>
                      <v-list-item-subtitle>{{ selectedPet.breed }}</v-list-item-subtitle>
                    </v-list-item>
                    <v-list-item>
                      <v-list-item-title>Color:</v-list-item-title>
                      <v-list-item-subtitle>{{ selectedPet.color }}</v-list-item-subtitle>
                    </v-list-item>
                    <v-list-item>
                      <v-list-item-title>Size:</v-list-item-title>
                      <v-list-item-subtitle>{{ selectedPet.size }}</v-list-item-subtitle>
                    </v-list-item>
                    <v-list-item>
                      <v-list-item-title>Last Seen:</v-list-item-title>
                      <v-list-item-subtitle>{{ selectedPet.lastSeenLocation }} on {{ formatDate(selectedPet.dateLost) }}</v-list-item-subtitle>
                    </v-list-item>
                  </v-list>
  
                  <h4 class="text-h6 mt-4 mb-2">Description</h4>
                  <p class="text-body-2">{{ selectedPet.description }}</p>
  
                  <div v-if="selectedPet.reward" class="mt-4">
                    <v-alert
                      type="warning"
                      variant="tonal"
                      class="mb-4"
                    >
                      <template v-slot:prepend>
<v-icon >mdi-currency-usd</v-icon>
</template>
                      <strong>Reward Offered:</strong> ${{ selectedPet.reward }}
                    </v-alert>
                  </div>
                </v-col>
  
                <v-col cols="12" md="4">
                  <v-card variant="outlined">
                    <v-card-title>Contact Owner</v-card-title>
                    <v-card-text>
                      <v-btn
                        color="success"
                        block
                        class="mb-2"
                        @click="contactOwner(selectedPet)"
                      >
                        <v-icon left>mdi-phone</v-icon>
                        Call Owner
                      </v-btn>
                      <v-btn
                        color="primary"
                        variant="outlined"
                        block
                        class="mb-2"
                        @click="showSightingForm = true"
                      >
                        <v-icon left>mdi-eye</v-icon>
                        Report Sighting
                      </v-btn>
                      <v-btn
                        color="info"
                        variant="outlined"
                        block
                        @click="sharePet(selectedPet)"
                      >
                        <v-icon left>mdi-share</v-icon>
                        Share
                      </v-btn>
                    </v-card-text>
                  </v-card>
  
                  <!-- Comments Section -->
                  <v-card variant="outlined" class="mt-4">
                    <v-card-title>Comments & Sightings</v-card-title>
                    <v-card-text class="pa-2" style="max-height: 300px; overflow-y: auto;">
                      <div
                        v-for="comment in selectedPet.comments"
                        :key="comment.id"
                        class="mb-3"
                      >
                        <v-card
                          variant="outlined"
                          :color="comment.type === 'sighting' ? 'success' : 'default'"
                          class="pa-2"
                        >
                          <div class="d-flex align-center mb-1">
                            <v-avatar size="24" class="mr-2">
                              <v-icon>mdi-account</v-icon>
                            </v-avatar>
                            <strong class="text-body-2">{{ comment.author }}</strong>
                            <v-spacer></v-spacer>
                            <v-chip
                              v-if="comment.type === 'sighting'"
                              color="success"
                              size="x-small"
                            >
                              Sighting
                            </v-chip>
                          </div>
                          <p class="text-body-2 mb-1">{{ comment.message }}</p>
                          <div class="text-caption text-grey">
                            {{ formatDate(comment.date) }}
                          </div>
                        </v-card>
                      </div>
                    </v-card-text>
                    
                    <!-- Add Comment Form -->
                    <v-card-actions class="flex-column align-stretch pa-3">
                      <v-textarea
                        v-model="newComment.message"
                        label="Add a comment or sighting report..."
                        variant="outlined"
                        rows="2"
                        hide-details
                      ></v-textarea>
                      <div class="d-flex mt-2">
                        <v-text-field
                          v-model="newComment.author"
                          label="Your name"
                          variant="outlined"
                          density="compact"
                          hide-details
                          class="mr-2"
                        ></v-text-field>
                        <v-select
                          v-model="newComment.type"
                          :items="[{title: 'Comment', value: 'comment'}, {title: 'Sighting', value: 'sighting'}]"
                          variant="outlined"
                          density="compact"
                          hide-details
                          class="mr-2"
                          style="max-width: 120px;"
                        ></v-select>
                        <v-btn
                          color="primary"
                          @click="addComment"
                          :disabled="!newComment.message || !newComment.author"
                        >
                          Post
                        </v-btn>
                      </div>
                    </v-card-actions>
                  </v-card>
                </v-col>
              </v-row>
            </div>
          </v-card-text>
        </v-card>
      </v-dialog>
  
    <!-- Submit Pet Form Modal -->
      <v-dialog
        v-model="showSubmitForm"
        max-width="600"
        scrollable
      >
        <v-card>
          <v-card-title>
            Report a Lost Pet
            <v-spacer></v-spacer>
            <v-btn
              icon
              variant="text"
              @click="showSubmitForm = false"
            >
              <v-icon>mdi-close</v-icon>
            </v-btn>
          </v-card-title>
  
          <v-card-text>
            <v-form ref="submitForm">
              <v-row>
                <v-col cols="12" md="6">
                  <v-text-field
                    v-model="newPet.name"
                    label="Pet Name *"
                    variant="outlined"
                    required
                  ></v-text-field>
                </v-col>
                <v-col cols="12" md="6">
                  <v-select
                    v-model="newPet.species"
                    :items="speciesOptions"
                    label="Species *"
                    variant="outlined"
                    required
                  ></v-select>
                </v-col>
              </v-row>
  
              <v-row>
                <v-col cols="12" md="6">
                  <v-text-field
                    v-model="newPet.breed"
                    label="Breed"
                    variant="outlined"
                  ></v-text-field>
                </v-col>
                <v-col cols="12" md="6">
                  <v-select
                    v-model="newPet.size"
                    :items="sizeOptions"
                    label="Size"
                    variant="outlined"
                  ></v-select>
                </v-col>
              </v-row>
  
              <v-row>
                <v-col cols="12" md="6">
                  <v-text-field
                    v-model="newPet.color"
                    label="Color/Markings"
                    variant="outlined"
                  ></v-text-field>
                </v-col>
                <v-col cols="12" md="6">
                  <v-text-field
                    v-model="newPet.dateLost"
                    label="Date Lost"
                    type="date"
                    variant="outlined"
                  ></v-text-field>
                </v-col>
              </v-row>
  
              <v-text-field
                v-model="newPet.lastSeenLocation"
                label="Last Seen Location *"
                variant="outlined"
                required
              ></v-text-field>
  
              <v-textarea
                v-model="newPet.description"
                label="Description *"
                variant="outlined"
                rows="3"
                required
              ></v-textarea>
  
              <v-row>
                <v-col cols="12" md="6">
                  <v-text-field
                    v-model="newPet.ownerName"
                    label="Your Name *"
                    variant="outlined"
                    required
                  ></v-text-field>
                </v-col>
                <v-col cols="12" md="6">
                  <v-text-field
                    v-model="newPet.ownerPhone"
                    label="Phone Number *"
                    variant="outlined"
                    required
                  ></v-text-field>
                </v-col>
              </v-row>
  
              <v-text-field
                v-model="newPet.reward"
                label="Reward Amount (optional)"
                type="number"
                variant="outlined"
                prefix="$"
              ></v-text-field>
  
              <v-checkbox
                v-model="newPet.hasMicrochip"
                label="Pet has microchip"
              ></v-checkbox>
            </v-form>
          </v-card-text>
  
          <v-card-actions>
            <v-spacer></v-spacer>
            <v-btn
              variant="text"
              @click="showSubmitForm = false"
            >
              Cancel
            </v-btn>
            <v-btn
              color="primary"
              @click="submitPet"
              :disabled="!isFormValid"
            >
              Submit Report
            </v-btn>
          </v-card-actions>
        </v-card>
      </v-dialog>
  
    <!-- Sighting Report Modal -->
      <v-dialog
        v-model="showSightingForm"
        max-width="500"
      >
        <v-card>
          <v-card-title>Report a Sighting</v-card-title>
          <v-card-text>
            <v-form>
              <v-text-field
                v-model="sightingReport.location"
                label="Where did you see this pet?"
                variant="outlined"
                prepend-inner-icon="mdi-map-marker"
              ></v-text-field>
              <v-text-field
                v-model="sightingReport.date"
                label="When did you see it?"
                type="datetime-local"
                variant="outlined"
              ></v-text-field>
              <v-textarea
                v-model="sightingReport.description"
                label="Additional details"
                variant="outlined"
                rows="3"
              ></v-textarea>
              <v-text-field
                v-model="sightingReport.contactName"
                label="Your name"
                variant="outlined"
              ></v-text-field>
            </v-form>
          </v-card-text>
          <v-card-actions>
            <v-spacer></v-spacer>
            <v-btn variant="text" @click="showSightingForm = false">Cancel</v-btn>
            <v-btn color="success" @click="submitSighting">Submit Sighting</v-btn>
          </v-card-actions>
        </v-card>
      </v-dialog>
  
    <!-- Snackbar for notifications -->
      <v-snackbar
        v-model="showSnackbar"
        :color="snackbarColor"
        timeout="3000"
      >
        {{ snackbarMessage }}
        <template v-slot:actions>
          <v-btn
            variant="text"
            @click="showSnackbar = false"
          >
            Close
          </v-btn>
        </template>
      </v-snackbar>
  </v-app>
</template>
  
<script setup>
import { ref, computed, onMounted } from 'vue'
  
// Reactive data
const quickSearch = ref('')
const showAdvancedFilters = ref(false)
const showPetModal = ref(false)
const showSubmitForm = ref(false)
const showSightingForm = ref(false)
const selectedPet = ref(null)
const listingsSection = ref(null)
const showSnackbar = ref(false)
const snackbarMessage = ref('')
const snackbarColor = ref('success')
  
// Filter state
const filters = ref({
  search: '',
  species: null,
  size: null,
  location: '',
  dateRange: null,
  sortBy: 'newest',
  hasReward: false,
  hasMicrochip: false
})
  
// Form data
const newPet = ref({
  name: '',
  species: null,
  breed: '',
  size: null,
  color: '',
  dateLost: '',
  lastSeenLocation: '',
  description: '',
  ownerName: '',
  ownerPhone: '',
  reward: null,
  hasMicrochip: false
})
  
const newComment = ref({
  message: '',
  author: '',
  type: 'comment'
})
  
const sightingReport = ref({
  location: '',
  date: '',
  description: '',
  contactName: ''
})
  
// Options for dropdowns
const speciesOptions = ['Dog', 'Cat', 'Bird', 'Rabbit', 'Other']
const sizeOptions = ['Small', 'Medium', 'Large', 'Extra Large']
const sortOptions = [
  { title: 'Newest First', value: 'newest' },
  { title: 'Oldest First', value: 'oldest' },
  { title: 'Name A-Z', value: 'name' },
  { title: 'Recently Lost', value: 'recent' }
]
const dateRangeOptions = [
  { title: 'Last 24 hours', value: '1' },
  { title: 'Last 3 days', value: '3' },
  { title: 'Last week', value: '7' },
  { title: 'Last month', value: '30' }
]
  
// Mock data
const pets = ref([
  {
    id: 1,
    name: 'Buddy',
    species: 'Dog',
    breed: 'Golden Retriever',
    color: 'Golden',
    size: 'Large',
    dateLost: '2024-01-15',
    lastSeenLocation: 'Central Park, NYC',
    description: 'Friendly golden retriever, responds to "Buddy". Has a red collar with tags.',
    image: '/placeholder.svg?height=200&width=300',
    ownerName: 'Sarah Johnson',
    ownerPhone: '(555) 123-4567',
    reward: 500,
    hasMicrochip: true,
    comments: [
      {
        id: 1,
        author: 'Mike Chen',
        message: 'I saw a dog matching this description near the playground yesterday around 3 PM.',
        date: '2024-01-16',
        type: 'sighting'
      },
      {
        id: 2,
        author: 'Lisa Park',
        message: 'Sharing this with my neighborhood group. Hope Buddy comes home soon!',
        date: '2024-01-16',
        type: 'comment'
      }
    ]
  },
  {
    id: 2,
    name: 'Whiskers',
    species: 'Cat',
    breed: 'Tabby',
    color: 'Gray and White',
    size: 'Medium',
    dateLost: '2024-01-10',
    lastSeenLocation: 'Oak Street, Brooklyn',
    description: 'Indoor cat, very shy. Gray tabby with white chest and paws.',
    image: '/placeholder.svg?height=200&width=300',
    ownerName: 'David Kim',
    ownerPhone: '(555) 987-6543',
    reward: null,
    hasMicrochip: false,
    comments: [
      {
        id: 3,
        author: 'Emma Wilson',
        message: 'I think I saw this cat under a car on Maple Street this morning.',
        date: '2024-01-17',
        type: 'sighting'
      }
    ]
  },
  {
    id: 3,
    name: 'Charlie',
    species: 'Dog',
    breed: 'Beagle',
    color: 'Brown and White',
    size: 'Medium',
    dateLost: '2024-01-12',
    lastSeenLocation: 'Riverside Park',
    description: 'Energetic beagle, loves people. Wearing a blue collar.',
    image: '/placeholder.svg?height=200&width=300',
    ownerName: 'Maria Rodriguez',
    ownerPhone: '(555) 456-7890',
    reward: 200,
    hasMicrochip: true,
    comments: []
  }
])
  
const successStories = ref([
  {
    id: 1,
    petName: 'Max',
    story: 'Max was found after 5 days thanks to a neighbor who saw our post and recognized him at the local park.',
    image: '/placeholder.svg?height=200&width=300',
    daysToReunite: 5
  },
  {
    id: 2,
    petName: 'Luna',
    story: 'Luna was hiding in a garage just two blocks away. A kind family took her in and contacted us immediately.',
    image: '/placeholder.svg?height=200&width=300',
    daysToReunite: 2
  },
  {
    id: 3,
    petName: 'Rocky',
    story: 'Rocky was found at the animal shelter after someone brought him in. Microchip helped us reunite quickly!',
    image: '/placeholder.svg?height=200&width=300',
    daysToReunite: 3
  }
])
  
// Computed properties
const filteredPets = computed(() => {
  let result = [...pets.value]
  
  // Apply search filter
  if (filters.value.search) {
    const searchTerm = filters.value.search.toLowerCase()
    result = result.filter(pet =>
      pet.name.toLowerCase().includes(searchTerm) ||
      pet.description.toLowerCase().includes(searchTerm) ||
      pet.breed.toLowerCase().includes(searchTerm) ||
      pet.lastSeenLocation.toLowerCase().includes(searchTerm)
    )
  }
  
  // Apply species filter
  if (filters.value.species) {
    result = result.filter(pet => pet.species === filters.value.species)
  }
  
  // Apply size filter
  if (filters.value.size) {
    result = result.filter(pet => pet.size === filters.value.size)
  }
  
  // Apply location filter
  if (filters.value.location) {
    const locationTerm = filters.value.location.toLowerCase()
    result = result.filter(pet =>
      pet.lastSeenLocation.toLowerCase().includes(locationTerm)
    )
  }
  
  // Apply date range filter
  if (filters.value.dateRange) {
    const days = parseInt(filters.value.dateRange)
    const cutoffDate = new Date()
    cutoffDate.setDate(cutoffDate.getDate() - days)
    result = result.filter(pet => new Date(pet.dateLost) >= cutoffDate)
  }
  
  // Apply reward filter
  if (filters.value.hasReward) {
    result = result.filter(pet => pet.reward && pet.reward > 0)
  }
  
    // Apply microchip filter
  if (filters.value.hasMicrochip) {
    result = result.filter(pet => pet.hasMicrochip)
  }
  
    // Apply sorting
  switch (filters.value.sortBy) {
    case 'oldest':
      result.sort((a, b) => new Date(a.dateLost) - new Date(b.dateLost))
      break
    case 'name':
      result.sort((a, b) => a.name.localeCompare(b.name))
      break
    case 'recent':
      result.sort((a, b) => new Date(b.dateLost) - new Date(a.dateLost))
      break
    default: // newest
      result.sort((a, b) => b.id - a.id)
  }
  
  return result
})
  
const hasActiveFilters = computed(() => {
  return filters.value.search ||
        filters.value.species ||
        filters.value.size ||
        filters.value.location ||
        filters.value.dateRange ||
        filters.value.hasReward ||
        filters.value.hasMicrochip
})
  
const isFormValid = computed(() => {
  return newPet.value.name &&
        newPet.value.species &&
        newPet.value.lastSeenLocation &&
        newPet.value.description &&
        newPet.value.ownerName &&
        newPet.value.ownerPhone
})
  
  // Methods
  const performQuickSearch = () => {
    filters.value.search = quickSearch.value
    scrollToListings()
  }
  
  const scrollToListings = () => {
    if (listingsSection.value) {
      listingsSection.value.$el.scrollIntoView({ behavior: 'smooth' })
    }
  }
  
  const openPetModal = (pet) => {
    selectedPet.value = pet
    showPetModal.value = true
  }
  
  const contactOwner = (pet) => {
    window.open(`tel:${pet.ownerPhone}`)
  }
  
  const sharePet = (pet) => {
    if (navigator.share) {
      navigator.share({
        title: `Help find ${pet.name}`,
        text: `${pet.name} is missing! Last seen at ${pet.lastSeenLocation}`,
        url: window.location.href
      })
    } else {
      navigator.clipboard.writeText(window.location.href)
      showNotification('Link copied to clipboard!', 'info')
    }
  }
  
  const clearFilters = () => {
    filters.value = {
      search: '',
      species: null,
      size: null,
      location: '',
      dateRange: null,
      sortBy: 'newest',
      hasReward: false,
      hasMicrochip: false
    }
    quickSearch.value = ''
  }
  
  const submitPet = () => {
    if (!isFormValid.value) return
  
    const newPetData = {
      id: pets.value.length + 1,
      ...newPet.value,
      image: '/placeholder.svg?height=200&width=300',
      comments: []
    }
  
    pets.value.unshift(newPetData)
    showSubmitForm.value = false
    showNotification('Pet report submitted successfully!', 'success')
    
    // Reset form
    newPet.value = {
      name: '',
      species: null,
      breed: '',
      size: null,
      color: '',
      dateLost: '',
      lastSeenLocation: '',
      description: '',
      ownerName: '',
      ownerPhone: '',
      reward: null,
      hasMicrochip: false
    }
  }
  
  const addComment = () => {
    if (!newComment.value.message || !newComment.value.author || !selectedPet.value) return
  
    const comment = {
      id: Date.now(),
      author: newComment.value.author,
      message: newComment.value.message,
      date: new Date().toISOString().split('T')[0],
      type: newComment.value.type
    }
  
    selectedPet.value.comments.push(comment)
    
    // Reset form
    newComment.value = {
      message: '',
      author: '',
      type: 'comment'
    }
  
    showNotification('Comment added successfully!', 'success')
  }
  
  const submitSighting = () => {
    if (!sightingReport.value.location || !selectedPet.value) return
  
    const sighting = {
      id: Date.now(),
      author: sightingReport.value.contactName || 'Anonymous',
      message: `Sighting reported at ${sightingReport.value.location}. ${sightingReport.value.description}`,
      date: sightingReport.value.date ? new Date(sightingReport.value.date).toISOString().split('T')[0] : new Date().toISOString().split('T')[0],
      type: 'sighting'
    }
  
    selectedPet.value.comments.push(sighting)
    showSightingForm.value = false
    
    // Reset form
    sightingReport.value = {
      location: '',
      date: '',
      description: '',
      contactName: ''
    }
  
    showNotification('Sighting report submitted!', 'success')
  }
  
  const showNotification = (message, color = 'success') => {
    snackbarMessage.value = message
    snackbarColor.value = color
    showSnackbar.value = true
  }
  
  const formatDate = (dateString) => {
    const date = new Date(dateString)
    const now = new Date()
    const diffTime = Math.abs(now - date)
    const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24))
    
    if (diffDays === 1) return 'yesterday'
    if (diffDays < 7) return `${diffDays} days ago`
    if (diffDays < 30) return `${Math.ceil(diffDays / 7)} weeks ago`
    return date.toLocaleDateString()
  }
  
  onMounted(() => {
    // Initialize any needed data
  })
  </script>
  
<style scoped>
  .hero-section {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  }
  
  .hero-gradient {
    background: linear-gradient(135deg, rgba(102, 126, 234, 0.9) 0%, rgba(118, 75, 162, 0.9) 100%);
  }
  
  .pet-card {
    transition: transform 0.2s ease-in-out;
    cursor: pointer;
  }
  
  .pet-card:hover {
    transform: translateY(-4px);
  }
  
  .pet-card-overlay {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    padding: 8px;
  }
  
  .bg-grey-lighten-5 {
    background-color: #fafafa !important;
  }
</style>