<script setup>
import { Link, router } from '@inertiajs/vue3'

defineProps({ students: Array })

const deleteStudent = (id) => {
    if (confirm('Are you sure you want to delete this student?')) {
        router.delete(`/students/${id}`, {
            preserveScroll: true
        })
    }
}
</script>

<template>
    <div class="p-6">
        <!-- Header -->
        <div class="flex justify-between items-center mb-6">
            <h1 class="text-3xl font-bold text-gray-800">
                Students
            </h1>

            <Link
                href="/students/create"
                class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-lg shadow transition"
            >
                + Add Student
            </Link>
        </div>

        <!-- Table Card -->
        <div class="bg-white shadow-lg rounded-xl overflow-hidden">
            <table class="min-w-full divide-y divide-gray-200">
                <thead class="bg-gray-100">
                    <tr>
                        <th class="px-6 py-3 text-left text-xs font-semibold text-gray-600 uppercase">Photo</th>
                        <th class="px-6 py-3 text-left text-xs font-semibold text-gray-600 uppercase">Name</th>
                        <th class="px-6 py-3 text-left text-xs font-semibold text-gray-600 uppercase">Email</th>
                        <th class="px-6 py-3 text-left text-xs font-semibold text-gray-600 uppercase">Course</th>
                        <th class="px-6 py-3 text-center text-xs font-semibold text-gray-600 uppercase">Action</th>
                    </tr>
                </thead>

                <tbody class="divide-y divide-gray-100">
                    <tr
                        v-for="student in students"
                        :key="student.id"
                        class="hover:bg-gray-50 transition"
                    >
                        <!-- Photo -->
                        <td class="px-6 py-4">
                            <img
                                v-if="student.photo_url"
                                :src="student.photo_url"
                                class="w-14 h-14 rounded-full object-cover border"
                            />
                            <div
                                v-else
                                class="w-14 h-14 flex items-center justify-center rounded-full bg-gray-200 text-gray-500 text-sm"
                            >
                                N/A
                            </div>
                        </td>

                        <!-- Name -->
                        <td class="px-6 py-4 font-medium text-gray-800">
                            {{ student.name }}
                        </td>

                        <!-- Email -->
                        <td class="px-6 py-4 text-gray-600">
                            {{ student.email }}
                        </td>

                        <!-- Course -->
                        <td class="px-6 py-4 text-gray-600">
                            {{ student.course }}
                        </td>

                        <!-- Action -->
                        <td class="px-6 py-4 text-center space-x-3">
                            <Link
                                :href="`/students/${student.id}/edit`"
                                class="text-blue-600 hover:text-blue-800 font-medium"
                            >
                                Edit
                            </Link>

                            <button
                                @click="deleteStudent(student.id)"
                                class="text-red-600 hover:text-red-800 font-medium"
                            >
                                Delete
                            </button>
                        </td>
                    </tr>

                    <!-- Empty State -->
                    <tr v-if="students.length === 0">
                        <td colspan="5" class="text-center py-8 text-gray-500">
                            No students found.
                        </td>
                    </tr>
                </tbody>
            </table>
        </div>
    </div>
</template>
