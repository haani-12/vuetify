<template>
  <v-container class="pa-6" max-width="600">
    <v-card>
      <v-card-title class="text-h5">Work Hours Calculator</v-card-title>
      <v-card-text>
        <v-form>
          <v-row>
            <!-- Start Date -->
            <v-col cols="12" sm="6">
              <v-menu
                v-model="menuStart"
                :close-on-content-click="false"
                transition="scale-transition"
                offset-y
              >
                <template #activator="{ props }">
                  <v-text-field
                    v-bind="props"
                    :model-value="startDate"
                    label="Start Date"
                    prepend-icon="mdi-calendar"
                    readonly
                  />
                </template>
                <v-date-picker
                  v-model="startDate"
                  :max="endDate || undefined"
                  @update:model-value="menuStart = false"
                />
              </v-menu>
            </v-col>

            <!-- End Date -->
            <v-col cols="12" sm="6">
              <v-menu
                v-model="menuEnd"
                :close-on-content-click="false"
                transition="scale-transition"
                offset-y
              >
                <template #activator="{ props }">
                  <v-text-field
                    v-bind="props"
                    :model-value="endDate"
                    label="End Date"
                    prepend-icon="mdi-calendar"
                    readonly
                  />
                </template>
                <v-date-picker
                  v-model="endDate"
                  :min="startDate || undefined"
                  @update:model-value="menuEnd = false"
                />
              </v-menu>
            </v-col>
          </v-row>

          <!-- Total Hours -->
          <v-row>
            <v-col cols="12">
              <v-text-field
                label="Total Working Hours"
                :model-value="totalHours"
                readonly
              />
            </v-col>
          </v-row>
        </v-form>
      </v-card-text>
    </v-card>
  </v-container>
</template>
<script setup>
import { ref, computed } from "vue";

const menuStart = ref(false);
const menuEnd = ref(false);

// IMPORTANT: These are Date objects
const startDate = ref(null);
const endDate = ref(null);

// Format date for text field
const formatDate = (date) => {
  if (!date) return "";
  return date.toISOString().split("T")[0];
};

const totalHours = computed(() => {
  if (!startDate.value || !endDate.value) return "";

  const start = new Date(startDate.value);
  const end = new Date(endDate.value);

  if (end < start) return "End date must be after start date";

  let workingDays = 0;
  const current = new Date(start);

  while (current <= end) {
    const day = current.getDay();
    if (day !== 0 && day !== 6) {
      workingDays++;
    }
    current.setDate(current.getDate() + 1);
  }

  return `${workingDays * 8} hours (${workingDays} working days)`;
});
</script>

<style scoped>
.v-card {
  border-radius: 16px;
  box-shadow: 0px 6px 20px rgba(0, 0, 0, 0.1);
}
</style>